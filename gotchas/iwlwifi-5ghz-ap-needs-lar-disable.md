# Gotcha: no 5 GHz access point while iwlwifi keeps LAR

## What happened

Measured on the AX200 (`05:00.0`, `wlp5s0`) of the PVE host `iartistique`, kernel
`7.2.15-ia`, on 2026-11-16. hostapd refuses every 5 GHz channel:

- channel 36 (5180 MHz): `Frequency 5180 (primary) not allowed for AP mode, flags: 0x30053 NO-IR`
- channel 149 (5745 MHz): `Frequency 5745 (primary) not allowed for AP mode, flags: 0x20053 NO-IR`
- both with the interface free (hostapd stopped), so it is not a busy-interface artefact.

The cause is LAR (Location Aware Regulatory). `iw reg get` reports
`phy#0 (self-managed)`: the firmware owns the regulatory domain, so
**every country hint is ignored** — `iw reg set FR`, the module parameter
`cfg80211.ieee80211_regdom=FR`, and hostapd's own `country_code=FR` all leave the
band `PASSIVE-SCAN`. The phy does learn a `alpha2` from the beacons it hears
(`CTRL-EVENT-REGDOM-CHANGE ... alpha2=FR`, later `DE`), but the channel flags stay
passive because the firmware table is intersected with it.

There is no way around it in the driver:

- upstream removed the escape hatch in `f06021a18fcf` ("iwlwifi: remove
  lar_disable module parameter", Luca Coelho, merged for 5.6); it existed up to 5.4
  (`v5.4 iwl-modparams.h:139`, `iwl-drv.c:1820`, `mvm/mvm.h:1308`);
- this kernel exposes no replacement: `/sys/module/iwlwifi/parameters/` has no
  `lar_disable`, and no INI/`enable_ini` key replaces it;
- the machine has no ACPI `WRDD` table, so the firmware gets no location either.

2.4 GHz is unaffected: the world regdomain allows `2402-2482` for AP, which is why
a 2.4 GHz AP starts normally.

## Rule

The `iwlwifi-lar-disable` entry of `kernel-src/patches/kernel.yml` restores the
parameter (field + `module_param_named` + the gate in `iwl_mvm_is_lar_supported()`).
It is **inert by default**: nothing changes unless the option is set. To use it:

    echo 'options iwlwifi lar_disable=1' > /etc/modprobe.d/iwlwifi-lar.conf
    modprobe -r iwlmvm iwlwifi && modprobe iwlwifi
    iw reg set FR
    iw reg get | sed -n '/^phy#/p'      # must NOT print "(self-managed)" any more

Do not default it on an image: LAR is the firmware's location-aware compliance, and
a card that relies on it would then follow whatever country userspace sets. Enable
it per machine, only where a 5 GHz AP is the goal.

## Verified

- `patch -p1 --fuzz=0 --dry-run` applies on vanilla sources of **7.2** and **7.3**
  (`iwl-modparams.h`, `iwl-drv.c`, `mvm/mvm.h`) — the manifest refuses a patch that
  does not apply, so the dry-run is the gate.
- `kernel_patch_list kernel.yml amd64 7.2.15` emits the entry with its resolved URL,
  and `kernel_patch_sha kernel.yml iwlwifi-lar-disable` returns the pinned digest.
- The patch is **not yet built into a deb**: the compiled proof (a 5 GHz AP actually
  starting) is still pending the next `linux-image` CI run.

# NVIDIA image

There is NO separate NVIDIA Containerfile anymore. The proprietary NVIDIA stack is derived at install time (owner decision 03/11/2026, P-757): the installer composes a derived image from the selected base payload and deploys it — the base payload ref tagged `<base>-nvidia` [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:423]. The standard image carries no NVIDIA user-space and no `linux-modules-nvidia` [src: file: tests/unit/test_packages_manifest.py:84].

## Why a derived image at install

- The user-space is binary-only and under the NVIDIA license: it is pulled from NVIDIA's OWN signed APT repository at derive time (cuda-keyring, the documented method), never hosted or published by us.
- The module package `linux-modules-nvidia` depends on one exact kernel version; the derived image starts `FROM` the base payload so it reuses the same kernel [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:335].
- The same-release and single-kernel guards of the retired hosted image are enforced verbatim in the generated containerfile: a module/user-space release mismatch or a second kernel directory fails the derive compose [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:343].

## The derive lane

- The GPU step records the base payload ref (`base`) then runs `derive gpu-<usage>-nvidia`, a local `podman build -q -t <base>-nvidia` of a generated containerfile: the base payload, the signed NVIDIA repo and the GPU set packages [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:423]. The compose command is overridable through `DC_GPU_DERIVE_CMD`.
- The NVIDIA user-space list (`nvidia-driver-libs`, `libcuda1`, `nvidia-smi`, `nvidia-persistenced`, the ICDs, the GSP firmware) is pinned in `NVIDIA_PKGS` [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:75]; the module side is the fused `linux-modules-gpu` set built in CI from NVIDIA's open-gpu-kernel-modules (the `linux-modules-nvidia` pair is absorbed, owner 09/11) [src: file: workflows/bootc-debs-builder/packages.yml:745].
- The GPU step records the base payload ref (`base`) then runs `derive gpu-<usage>-nvidia`, a local `podman build -q -t <base>-nvidia` of a generated containerfile: the base payload, the signed NVIDIA repo and the GPU set packages [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:425]. The compose command is overridable through `DC_GPU_DERIVE_CMD`.
- The NVIDIA user-space list (`nvidia-driver-libs`, `libcuda1`, `nvidia-smi`, `nvidia-persistenced`, the ICDs, the GSP firmware) is pinned in `NVIDIA_PKGS` [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:75]; the module side is the `linux-modules-nvidia` plan deb built in CI from NVIDIA's open-gpu-kernel-modules at the release of the user-space [src: file: workflows/bootc-debs-builder/packages.yml:684].
- The generated containerfile carries `LABEL org.daemoncores.requires-eula="nvidia"` [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:394].
- The alternate engine `DC_GPU_DERIVE_ENGINE=apt2ostree` composes the derived DEPLOYMENT on an ostree base ref (`ostree:<repo>#<ref>`) with the upstream tool fetched at live-build by the `Containerfile.iso` `apt2ostree-fetch` step (pin `d5c31086`, never hosted by us): owner arbitration 2026-11-04. Model and exact gaps in [iso-installer-design](iso-installer-design) [src: file: src/buildisopreinstall/usr/libexec/debian-bootc/gpu-set-stage.py:456].

## Installer

- The EULA consent is asked at the GPU step (`nvidiaConsent`), and the live helper `nvidia-eula-stage` refuses any install path of the derived image until the acceptance is recorded (the `gpu_security` template).
- With consent the installer deploys the derived ref `<base>-nvidia`, never the clean base: the GPU step overwrites the recipe `imgref` [src: file: workflows/bootc-debs-builder/bootc_installer/utils/gpu_config.py:265].

## Unchanged

- The `gaming` and `ia` usage profiles stay available for every vendor, NVIDIA included; `dc-gpu` loads the NVIDIA modules only when the profile is not `gaming` and the consent file exists.
- Module signature enforcement stays an install-time choice (`sigEnforce`).
- The `nvidia-eula-stage` helper, the `linux-modules-nvidia` debs and the GPU kconfig are required by the derived lane and stay.
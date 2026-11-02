# Gotcha: systemd-networkd is not a separate apt package on Debian Trixie

## Behaviour

`apt install systemd-networkd` fails with "Unable to locate package systemd-networkd" on
Debian Trixie. The binary `/lib/systemd/systemd-networkd` ships inside the base `systemd`
package — there is no separate deb for it in either the Debian or the custom bootc APT
repositories used by this project.

## Rule

Do **not** add `systemd-networkd` to any `apt install` list in any Containerfile.
The binary is already present through the `systemd` dependency that every image pulls.

To enable it, use `systemctl enable systemd-networkd.service` in the build RUN of the
image that needs it — the unit files are also part of `systemd`.

## Source

On Trixie the networkd binary and its unit files are shipped by the `systemd` package, not
by a separate package.

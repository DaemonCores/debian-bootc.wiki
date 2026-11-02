# NVIDIA image

`Containerfile.nvidia` builds a separate amd64 image on top of the full image. It adds the NVIDIA proprietary user-space and the NVIDIA open kernel modules; the full image carries neither [src: file: Containerfile.nvidia:35] [src: file: Containerfile.nvidia:40].

## Why a separate image

- The user-space is binary-only and under the NVIDIA license, so the acceptance follows the image, not the hardware or the usage profile.
- The module package `linux-modules-nvidia` depends on one exact kernel version. The image therefore starts `FROM ${BASE_IMAGE}` and reuses the parent kernel; the build fails if a second kernel directory appears or if the module and `libcuda1` are not the same NVIDIA release [src: file: Containerfile.nvidia:17] [src: file: Containerfile.nvidia:45].

## Build

- The `org.daemoncores.arches="amd64"` label limits the CI matrix and the installer entry to amd64 [src: file: Containerfile.nvidia:25].
- The shared `build-arch.sh` of DaemonCores-CI detects the `FROM ${BASE_IMAGE}` and builds this image after its parent passes, so no CI change is needed.
- The image inherits the version labels of its parent.

## Installer

- `gen-recipe.py` lists the image as its own `images` entry and copies the `org.daemoncores.requires-eula` label into an `eula` field of that entry only.
- The `gpu_security` step asks for the license (type `ACCEPT`) when the selected image has an `eula` field, and the live helper `nvidia-eula-stage image <imgref>` refuses the install until the acceptance is recorded.
- The recipe sets `live_image_selection` so the live ISO shows the image picker.

## Unchanged

- The `gaming` and `ia` usage profiles stay available for every vendor, NVIDIA included; `dc-gpu` loads the NVIDIA modules only when the profile is not `gaming` and the consent file exists.
- Module signature enforcement stays an install-time choice (`sigEnforce`).

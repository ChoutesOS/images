<p align="center">
  <img src="https://raw.githubusercontent.com/ChoutesOS/.profile/main/assets/banner.png" alt="ChoutesOS" width="100%">
</p>

<p align="center">
  <a href="https://choutes.com">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://choutes.com/download.html">Download</a> &nbsp;&middot;&nbsp;
  <a href="https://help.choutes.com">Help Center</a> &nbsp;&middot;&nbsp;
  <a href="https://blog.choutes.com">News</a> &nbsp;&middot;&nbsp;
  <a href="https://discord.gg/nYdsKv7Fra">Discord</a> &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/@ChoutesOS">YouTube</a> &nbsp;&middot;&nbsp;
  <a href="https://www.facebook.com/ChoutesOS">Facebook</a> &nbsp;&middot;&nbsp;
  <a href="https://www.tiktok.com/@choutesproject">TikTok</a> &nbsp;&middot;&nbsp;
  <a href="https://choutes.com/donate.html">Donate</a>
</p>

# ChoutesOS installation image

The build of the ChoutesOS live and installation image (ISO). The image starts straight into the installer, and the installer installs ChoutesOS from the internet, so a new image is needed only when the image itself changes. Installed computers get their updates from [packages.choutes.com](https://packages.choutes.com).

## What the image does

- **Boot:** GRUB starts the image on both UEFI and BIOS computers, from a USB stick or a DVD. The boot menu shows for 10 seconds with two choices: install ChoutesOS, or compatibility mode (basic graphics with `nomodeset`) for graphics cards that do not show the installer.
- **Kernel:** the live system runs the LTS kernel (`linux-lts`). The installed system gets the ChoutesOS kernel, `linux-choutes`.
- **Installer:** the installer from [ChoutesOS/install](https://github.com/ChoutesOS/install) installs every app of `profile/applications.yaml`: system packages, the ChoutesOS packages, the AUR packages built into the image, and Flatpak apps from Flathub.
- **First start:** no account is made during installation. At the first start, ChoutesOS asks for the language, keyboard, time zone, network and computer name, and creates the first account.
- **Version:** the image has no version and is named `choutesos-x86_64.iso`. The installed system takes its version from the `choutes-release` package.

## Layout

| Path | Contents |
| --- | --- |
| `build-iso.sh` | Builds the image on your computer in one command |
| `installer-pkg/` | The installer package of the image |
| `profile/applications.yaml` | Every app and package the installer installs: system packages, AUR packages and Flatpak apps |
| `profile/live-packages.x86_64` | The packages of the live system |
| `profile/` | Boot configuration and files of the live system |
| `scripts/build.sh` | Builds the ISO |
| `scripts/mkarchiso-bios-grub.sh` | Adds GRUB for BIOS computers to the image builder |
| `scripts/build-aur.sh` | Builds the AUR packages of the list at their pinned versions |
| `scripts/prepare-flatpaks.sh` | Prepares the Flatpak apps of the list |
| `scripts/manifest.py` | Reads `applications.yaml` for the other scripts |
| `scripts/trust-key.sh` | Adds the ChoutesOS package signing key to your package keyring |
| `scripts/qemu.sh` | Starts an ISO in a virtual machine, in UEFI or BIOS mode, with or without network |

## Building

You need a ChoutesOS computer with `archiso`, `grub`, `base-devel`, `git`, `python-yaml` and `squashfs-tools`, the ChoutesOS signing key trusted (`scripts/trust-key.sh`), `sudo` and an internet connection.

Run `bash build-iso.sh` as your own user, or `bash build-iso.sh --release` for the smaller, slower compression of published images. It checks the tools, builds the AUR packages and the installer into a local repository, then builds the image with `scripts/build.sh`. The result is `~/choutes-work/iso-online/out/choutesos-x86_64.iso` with its SHA-256 checksum.

## Testing in a virtual machine

```
scripts/qemu.sh --uefi path/to/choutesos-x86_64.iso
scripts/qemu.sh --bios path/to/choutesos-x86_64.iso
scripts/qemu.sh --uefi --disk ~/vm/choutes.qcow2 path/to/choutesos-x86_64.iso
scripts/qemu.sh --uefi --offline --disk ~/vm/choutes.qcow2 path/to/choutesos-x86_64.iso
```

`--disk` creates a 40 GiB virtual disk to install on, and `--offline` removes the network card to test an installation without internet. UEFI mode needs `edk2-ovmf`.

## Known limits

- Secure Boot must be turned off in the firmware settings to start the image. It can be turned on after installation; see [Secure Boot](https://help.choutes.com/secure-boot.html) in the Help Center.
- The desktop session is Wayland. A virtual machine needs a graphics device with KMS support, such as `virtio-vga`.
- The image uses the open graphics drivers. On a computer with NVIDIA graphics, install the NVIDIA driver after installation in Settings > Driver Manager.

## Help and bug reports

Ask on the [ChoutesOS Discord server](https://discord.gg/nYdsKv7Fra) or open an issue in this repository. To report a security problem, follow the [security policy](https://github.com/ChoutesOS/.profile/blob/main/SECURITY.md). You can also write to me at [admin@choutes.com](mailto:admin@choutes.com).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

---

<sub>ChoutesOS is developed by Wafiq (Choutes Project) in Malaysia. The ChoutesOS name, logo and artwork are not covered by the license of this repository.</sub>

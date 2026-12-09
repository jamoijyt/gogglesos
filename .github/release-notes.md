Goggles OS 26.04, built from this release's source by GitHub Actions. Pick the edition for your graphics card:

| Edition | For | Files |
|---|---|---|
| **NVIDIA** (recommended) | GeForce GTX 900 series up to RTX 40 series; also works on AMD and Intel | `gogglesos-26.04-nvidia-amd64.iso.001`, `.002`, … |
| **NVIDIA RTX 50** | GeForce RTX 50 series (NVIDIA's open modules; not for GTX 10 or 900 series) | `gogglesos-26.04-nvidia-open-amd64.iso.001`, `.002`, … |

If the NVIDIA RTX 50 files aren't listed below, that edition didn't make it into this release; it follows in a later one.
| **AMD / Intel** | Radeon and Intel graphics (Mesa only, smaller) | `gogglesos-26.04-amd-amd64.iso.001`, `.002`, … |

### Joining the parts

GitHub doesn't take files over 2 GB, so each ISO comes in numbered parts. Download **every part of your edition** into one folder, then join them into the ISO:

- **Windows, with 7-Zip:** right-click the `.001` file > 7-Zip > *Combine files*.
- **Windows, in PowerShell** (NVIDIA edition with three parts shown; list every part you have, in order):
  ```
  cmd /c copy /b gogglesos-26.04-nvidia-amd64.iso.001+gogglesos-26.04-nvidia-amd64.iso.002+gogglesos-26.04-nvidia-amd64.iso.003 gogglesos-26.04-nvidia-amd64.iso
  ```
- **Linux:** `cat gogglesos-26.04-nvidia-amd64.iso.0* > gogglesos-26.04-nvidia-amd64.iso`

Then check the joined ISO against its `.sha256` file (PowerShell: `Get-FileHash .\gogglesos-26.04-nvidia-amd64.iso -Algorithm SHA256`), and write it to a USB stick with Rufus (DD Image mode) or balenaEtcher.

Installation steps and edition details: https://jamoijyt.github.io/gogglesos/#download

Already running Goggles OS? You don't need the ISO: **Goggles Update** brings an installed system up to this release.

> Goggles OS is in early development. Test in a virtual machine, or keep backups, before installing it on a PC you rely on.

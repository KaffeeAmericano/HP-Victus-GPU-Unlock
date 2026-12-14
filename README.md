# HP Victus RTX 4070 Laptop GPU — UEFI test report

[한국어](README.ko.md) · [Read-only setup and recovery](SETUP.md)

On 2026-11-03, a read-only UEFI loader detected PCI device `10de:2820` on an HP Victus 16-r0xxx with BIOS F.30 and GPU VBIOS 95.06.1e.00.35. Two subsequent runs recorded a completed GPU transaction and the start of the Windows Boot Manager handoff. The logs end at the handoff. Windows-side persistence and performance remain unverified.

## Recorded observations

| Run | Result before the Windows handoff |
| --- | --- |
| Read-only | GPU detected and sampled. The loader reported no GPU writes. |
| Transaction 1 | Loader reported completion. The final Ada selector and privilege checks returned true. |
| Transaction 2 | Loader reported the same completion and final checks. |

The checks above are loader diagnostics. A historical Windows snapshot lists NVIDIA driver 592.82 and 8,188 MiB of VRAM. The December inspection found driver 610.91 with the same VBIOS. A matched baseline and modified run under the same driver and workload is still missing.

## Source and licensing

- The local UEFI checkout, [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker/tree/e032fbd861d5ae172c89d9292fcec27f6ca6618e), is GPL-2.0-only according to its Cargo manifest and README.
- The local Linux reference, [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock/tree/7eb51bccae0a0b7e599e084d971170e9a1e82d0c), identifies the kernel module and packaging as GPL-2.0-only and documents separate firmware notices.
- Both checkouts were clean at their locally recorded `origin/main` revisions. The local work produced build and USB staging artifacts and test logs. No project-specific source patch was identified. This draft contains original documentation and summaries. Its publication license is pending review.

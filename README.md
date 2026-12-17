# youss-kernel

Personal GitHub Actions build of a Redmi Note 8 (ginkgo) kernel.

- Base tree: [FlopKernel-Series/flop_trinket-mi_kernel](https://github.com/FlopKernel-Series/flop_trinket-mi_kernel), pinned commit `6fc28c03`
- Linux 4.14.357-openela, KernelSU-Next (manual hook) + SuSFS variant by default
- Target: Project Infinity X v3.12 (Android 16), non-dynamic, OrangeFox recovery
- Output: AnyKernel3 flashable zip as a workflow artifact, with SHA256SUMS

Run it from the Actions tab ("Build ginkgo kernel", choose variant
`k` = KernelSU-Next+SuSFS or `vanilla` = no root).

Before flashing: back up boot + dtbo in recovery. After flashing the
KernelSU variant, update the KernelSU-Next manager to match the kernel
version built in (v3.4.2 / 33355 for the pinned tree).

All kernel work belongs to the FloppyKernel authors; this repo only
contains the build workflow.

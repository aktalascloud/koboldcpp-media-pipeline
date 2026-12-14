# KoboldCpp Media Pipeline

[Русский](README.ru.md) · [Download](https://github.com/aktalascloud/koboldcpp-media-pipeline/releases/latest) · [API](docs/UNIFIED-API.md) · [Core](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/tag/v1.127-20261214-d7e2d9b5)

One Windows API for images, video, music and effects. MOSS stays resident for photos. Wan and YuE2 load on demand. SA3 runs on the CPU.

**Start**. Extract `media-pipeline-code.zip`, follow the [setup guide](docs/BUILD.md) to run `Setup.ps1`, then launch `KoboldCpp.exe`. For an adjacent installation, use `Start-Local.cmd`. [Dependencies and hashes](release-assets.json) · [Models](https://huggingface.co/TalasCloud)

**December 14, 2026**. Setup installs Core `d7e2d9b5` with corrected image component preloading. Model and runtime pins are unchanged. [Checks and limits](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/blob/v1.127-20261214-d7e2d9b5/results/mainstream-2026-12-14.md)

[MOSS comparison](docs/evidence/moss-2026-12-14.md) · 28 renders across two models and six LoRA settings, plus one end-to-end Normal request.

**November 18 test**. LightVAE-Pro decoded 17 Wan frames in a median 33.04 s with CPU state and 30.53 s with GPU state. RGB matched across two runs per variant. [Data](docs/evidence/lowlevel-media-20261118.json) · [Examples and measurements](docs/evidence/) · [Patches](patches/)

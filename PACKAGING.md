# Private Registry build

- Upstream author: Luis Quesada Torres (lquesada).
- Upstream source: https://github.com/lquesada/ComfyUI-Inpaint-CropAndStitch/tree/6005efc02f7745649118edd89cdd084c2b9bd3ae
- Registry release: `lquesada/comfyui-inpaint-cropandstitch@3.0.20`.
- Input ZIP: https://cdn.comfy.org/lquesada/comfyui-inpaint-cropandstitch/3.0.20/node.zip
- Input ZIP SHA-256: `1558dd6c6d5ec3e8771edb322f240ff2eab6eed6e930675008a074b2cb331450`.
- License: GPL-3.0. The original LICENSE and source credits are included. The complete runtime source and browser extension are included in this ZIP.

The runtime code, node IDs, tensor interfaces, and browser asset are unchanged from the verified release commit. The private Registry identity and display name were changed. Upstream CI, example screenshots, and tests are available from the pinned source link. The archive has no node-install hooks or package-install requirements.

The ComfyUI application image supplies NumPy, PyTorch, torchvision, Pillow and SciPy. The node itself has no additional runtime dependencies or network assets. The sample CPU check uses a synthetic solid image and mask, runs both registered nodes in a prompt, and checks the resulting pixel colors and resolution. The GPU execution mode requires an independently validated CUDA deployment and remains available.

## Offline acceptance

- Platform: Linux x86_64 (Ubuntu 24.04), 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] 2.14.1+cpu glibc 2.39.
- Manager 4.6 and comfy-cli 1.29.0 rejected an incorrect ZIP digest and installed the validated artifact without pip, uv or node install hooks. The tool and application Python distributions were unchanged.
- ComfyUI registered the expected node IDs with external networking disabled.
- Representative workflow passed: crop 64×64 and stitch blue patch into original red 96×80 image.

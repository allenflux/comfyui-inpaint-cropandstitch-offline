# Private Registry build

- Upstream author: Luis Quesada Torres (lquesada).
- Upstream source: https://github.com/lquesada/ComfyUI-Inpaint-CropAndStitch/tree/6005efc02f7745649118edd89cdd084c2b9bd3ae
- Registry release: `lquesada/comfyui-inpaint-cropandstitch@3.0.20`.
- Input ZIP: https://cdn.comfy.org/lquesada/comfyui-inpaint-cropandstitch/3.0.20/node.zip
- Input ZIP SHA-256: `1558dd6c6d5ec3e8771edb322f240ff2eab6eed6e930675008a074b2cb331450`.
- License: GPL-3.0. The original LICENSE and source credits are included. The complete runtime source and browser extension are included in this ZIP.

For private Registry release 3.0.20, the runtime code, node IDs, tensor interfaces, and browser asset matched the verified release commit. That build changed the private Registry identity and display name. Upstream CI, example screenshots, and tests are available from the pinned source link. The archive has no node-install hooks or package-install requirements.

The ComfyUI application image supplies NumPy, PyTorch, torchvision, Pillow and SciPy. The node itself has no additional runtime dependencies or network assets. The sample CPU check uses a synthetic solid image and mask, runs both registered nodes in a prompt, and checks the resulting pixel colors and resolution. The GPU execution mode requires an independently validated CUDA deployment and remains available.

## Offline acceptance of private Registry release 3.0.20

- Platform: Linux x86_64 (Ubuntu 24.04), 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] 2.14.1+cpu glibc 2.39.
- Manager 4.6 and comfy-cli 1.29.0 rejected an incorrect ZIP digest and installed the validated artifact without pip, uv or node install hooks. The tool and application Python distributions were unchanged.
- ComfyUI registered the expected node IDs with external networking disabled.
- Representative workflow passed: crop 64×64 and stitch blue patch into original red 96×80 image.

## Private Registry update 3.0.21

- Derived from private Registry release 3.0.20, ZIP SHA-256 `55d15220f0be5e58bea638b8122da1257635c2ac35ce86a10180f33f4cf91e45`.
- The private Registry build modified the runtime source on 2026-12-10 to preflight memory before tensor normalization, canvas allocation, resizing, mask operations, stitching, transfers and output stacking.
- Pillow resizing and SciPy hole filling run on the host in either device mode. Accelerator transfers and tensor mask/stitch operations also check the selected device.
- Stitching stages one image at a time without changing the cached stitcher input. CPU dilation uses SciPy's separable rectangular filter for the same flat footprint.
- The archive preserves the upstream GPL-3.0 license, attribution, node IDs, and original browser asset.

Maintenance repository: https://github.com/allenflux/comfyui-inpaint-cropandstitch-offline
Upstream repository: https://github.com/lquesada/ComfyUI-Inpaint-CropAndStitch

## Memory acceptance

- Workflow checks ran without external network on Linux x86_64, Python 3.12 and PyTorch CPU.
- The real ComfyUI RAM guard accepted a request at its estimated budget and rejected a request one byte above the injected available RAM, before the guarded allocation. The next small workflow succeeded in the same service process.
- Probed guard: Inpaint normalize image (276480 bytes).
- Observed service and container metrics: cgroup_limit=2621440000 bytes, cgroup_peak=528228352 bytes, VmHWM:	  560788 kB, oom_kill_delta=0.
- CUDA budget refusal and CUDA OOM recovery were tested by injection. Physical CUDA peak memory and model-dependent inference were outside this test.
- The unmocked cgroup limit also rejected the oversized request. Inpaint resize image on CPU needs 12.01 GiB of available RAM, but only 1.95 GiB is available. Reduce the size of the requested output.
- Representative workflow passed: crop 64×64 and stitch blue patch into original red 96×80 image.

## Schema verification 3.0.22

The `comfy-nodes.json` records all 2 node IDs and their schemas as observed in the cached `comfyui:0.46.0-5090-test` Linux x86_64 image in CPU mode with no external networking and a 2.5 GiB memory limit. This revision adds the manifest.

## CPU guard compatibility 3.0.23

The package uses ComfyUI’s allocation preflight when available. If the ComfyUI version only exposes available memory, the CPU preflight uses `model_management.get_free_memory(cpu)` and keeps a 10% margin. The cached target image reports available memory within the container’s cgroup limit.

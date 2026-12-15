# Inpaint Crop & Stitch

[简体中文](README.md) · English

## About

Crop around a mask, inpaint the smaller image, and stitch the result back into the original at the recorded coordinates.

**Features**

- Define the surrounding context with a separate mask
- Set outpainting margins per side and adjust the mask blend width
- Carry crop geometry through the `stitcher` output

<details>
<summary>Supported options for common parameters</summary>

- [✂️ Inpaint Crop](#node-1) · `device_mode`  
  `cpu (compatible)` · `gpu (much faster)`
- [✂️ Inpaint Crop](#node-1) · `downscale_algorithm`  
  `nearest` · `bilinear` · `bicubic` · `lanczos` · `box` · `hamming`
- [✂️ Inpaint Crop](#node-1) · `upscale_algorithm`  
  `nearest` · `bilinear` · `bicubic` · `lanczos` · `box` · `hamming`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Inpaint a crop and stitch it back</summary>

1. Mask the area to edit.
2. Crop with surrounding context.
3. Inpaint the cropped image.
4. Stitch back at the original coordinates.

Nodes · [✂️ Inpaint Crop](#node-1) · [✂️ Inpaint Stitch](#node-2)

![Inpaint a crop and stitch it back (Chinese diagram)](docs-cn/art/workflow.svg)

![✂️ Inpaint Crop wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Crop and stitch round trip</summary>

The CPU workflow crops with a full mask and stitches the unedited crop back with a `4`-pixel blend.

Example node · [✂️ Inpaint Crop](#node-1)

![Crop and stitch round trip](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

[Crop and stitch round trip · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/049-inpaint-crop-stitch.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-inpaint-cropandstitch-offline@3.0.23 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `✂️ Inpaint Crop`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>✂️ Inpaint Crop</summary>

Workflow ID `InpaintCropImproved` · Menu `inpaint`

![✂️ Inpaint Crop · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `context_from_mask_extend_factor` | `FLOAT` | 1.0 to 100.0 |
| Required | `device_mode` | `COMBO` | Dropdown |
| Required | `downscale_algorithm` | `COMBO` | Dropdown |
| Required | `extend_down_factor` | `FLOAT` | 0.01 to 100.0 |
| Required | `extend_for_outpainting` | `BOOLEAN` | Boolean |
| Required | `extend_left_factor` | `FLOAT` | 0.01 to 100.0 |
| Required | `extend_right_factor` | `FLOAT` | 0.01 to 100.0 |
| Required | `extend_up_factor` | `FLOAT` | 0.01 to 100.0 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask_blend_pixels` | `INT` | 0 to 256 |
| Required | `mask_expand_pixels` | `INT` | 0 to 16384 |
| Required | `mask_fill_holes` | `BOOLEAN` | Boolean |
| Required | `mask_hipass_filter` | `FLOAT` | 0 to 1 |
| Required | `mask_invert` | `BOOLEAN` | Boolean |
| Required | `output_padding` | `COMBO` | Dropdown |
| Required | `output_resize_to_target_size` | `BOOLEAN` | Boolean |
| Required | `output_target_height` | `INT` | 64 to 16384 |
| Required | `output_target_width` | `INT` | 64 to 16384 |
| Required | `preresize` | `BOOLEAN` | Boolean |
| Required | `preresize_max_height` | `INT` | 0 to 16384 |
| Required | `preresize_max_width` | `INT` | 0 to 16384 |
| Required | `preresize_min_height` | `INT` | 0 to 16384 |
| Required | `preresize_min_width` | `INT` | 0 to 16384 |
| Required | `preresize_mode` | `COMBO` | Dropdown |
| Required | `upscale_algorithm` | `COMBO` | Dropdown |
| Optional | `mask` | `MASK` | Mask |
| Optional | `optional_context_mask` | `MASK` | Mask |
| Output 1 | `stitcher` | `STITCHER` | — |
| Output 2 | `cropped_image` | `IMAGE` | Image batch |
| Output 3 | `cropped_mask` | `MASK` | Mask |

</details>

<a name="node-2"></a>

<details>
<summary>✂️ Inpaint Stitch</summary>

Workflow ID `InpaintStitchImproved` · Menu `inpaint`

![✂️ Inpaint Stitch · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inpainted_image` | `IMAGE` | Image batch |
| Required | `stitcher` | `STITCHER` | — |
| Output 1 | `image` | `IMAGE` | Image batch |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)

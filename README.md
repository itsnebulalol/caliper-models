# Caliper Models

Core ML models the Caliper dashboard downloads at runtime. They are published as release assets, one release per model
version, and the app checks each file's size and SHA-256 before compiling it on the device.

## Lane detection (`lanes-<version>`)

`LaneDetector.mlpackage`, split into its three files so they can sit side by side in a release:

| Asset | Path in the package |
|---|---|
| `Manifest.json` | `Manifest.json` |
| `model.mlmodel` | `Data/com.apple.CoreML/model.mlmodel` |
| `weight.bin` | `Data/com.apple.CoreML/weights/weight.bin` |

Converted from [Ultra-Fast-Lane-Detection v2](https://github.com/cfzd/Ultra-Fast-Lane-Detection-v2) (CULane,
ResNet-18): row-anchor head only, ImageNet normalization and decoding built in, weights palettized to 4 bits. Input is
the bottom of a camera frame scaled to 1600 × 320; outputs are `positions` and `existence`, each 72 row anchors × 4 lanes.

The weights are © 2022 Zequn Qin under the MIT License (see `LICENSE`). They were trained on
[CULane](https://xingangpan.github.io/projects/CULane.html), a research dataset.

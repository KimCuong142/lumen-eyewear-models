# lumen-eyewear-models

Static CDN host for the ONNX models used by the LUMEN Eyewear Studio virtual try-on demo.

- `resnet18_v2.onnx`: BiSeNet face parsing (`yakhyo/face-parsing`, code MIT; CelebAMask-HQ weights are for non-commercial research/evaluation only).
- `migan_256_ffhq.onnx`: MI-GAN 256×256 FFHQ inpainting (`Picsart-AI-Research/MI-GAN`, code MIT; FFHQ weights are for non-commercial research/evaluation only).
- `manifest.json`: SHA-256 hashes, byte sizes, and verified tensor specs.

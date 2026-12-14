# Scan Studio models

Optional Core ML models for the Scan Studio iPhone app. Each file is an uncompressed (stored) zip containing a `.mlpackage`; the text reader zips also contain the matching `dict.txt` character dictionary. The app checks the SHA-256 below after downloading and compiles the model on the iPhone.

All models are redistributed under their upstream licenses (see `LICENSES/`). They were converted from the upstream weights to Core ML (FP16); no retraining was done.

| File | Model | Source | License | License text | Size (bytes) | SHA-256 |
|---|---|---|---|---|---|---|
| `DocCornerFastViTSA24.mlpackage.zip` | Larger corner model (DocAligner FastViT-SA24) | DocAligner by DocsaidLab, https://github.com/DocsaidLab/DocAligner | Apache-2.0 | [LICENSES/DocAligner-Apache-2.0.txt](LICENSES/DocAligner-Apache-2.0.txt) | 41726823 | `fb63935c74c6757a26107e87180f48dda383d1f724cf0e7b9330e6205a3a2003` |
| `UVDocGrid.mlpackage.zip` | Page flattening (UVDoc) | UVDoc by Tanguy Magne, https://github.com/tanguymagne/UVDoc | MIT | [LICENSES/UVDoc-MIT.txt](LICENSES/UVDoc-MIT.txt) | 15858518 | `3256d70e70a1f6c50b2b40baa7dea005ce1fda1aa600170965a2296223612b1e` |
| `DocShadowSD7K.mlpackage.zip` | Shadow removal (DocShadow-SD7K) | DocShadow by CXH-Research, https://github.com/CXH-Research/DocShadow-SD7K | MIT | [LICENSES/DocShadow-MIT.txt](LICENSES/DocShadow-MIT.txt) | 63431638 | `43fe276e7fa49a0e8530f06c804adf67e10defdaecceb079902d034881102de0` |
| `PPOCRDet.mlpackage.zip` | Text finder (PP-OCRv5 mobile det) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 2487441 | `d58922c5b89e58dc9b2e3c7631602f6772a211dc7fc07a6a1293c06b188ad3f3` |
| `MoireViT.mlpackage.zip` | Moire detector (ViT-small) | WUCHAN/document-moire-detector-ONNX (from Jwalit/document-moire-detector), https://huggingface.co/WUCHAN/document-moire-detector-ONNX | Apache-2.0 | [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt) | 43475592 | `465fb62c78de4f8b1c429c1d6b09518f7ee14a9354012b02d1648ad83e03c56a` |
| `PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Chinese, Japanese, English (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 8436045 | `8f704da5fdb0f70bf20634179dd008294abb59fe7e714148b7e0b867a719937a` |
| `en_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: English (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/en_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4020298 | `123071e19b1cc863f4960cf7204291690101520df1d8449fce9ef156abf4798a` |
| `latin_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Latin scripts (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/latin_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4118316 | `e8ef7deae975c7f9fa7141d6603d04fad1e5067173d6903f44ba7e0cb0dbdc87` |
| `arabic_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Arabic, Persian, Urdu (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/arabic_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4096521 | `334c64d84ca58984b372f71ee583ab6c403b832eb143e98c8f019913d0c5095f` |
| `cyrillic_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Cyrillic (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/cyrillic_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4121855 | `b3cd7219ed48acd06b68856d4dbf9e7d513598b3088da28c891008060e4080ae` |
| `eslav_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: East Slavic (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/eslav_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4040181 | `fb145f774f27463a77a5c7f3a8f1e4286253d7ed22a6b46a98910cbc0f809655` |
| `devanagari_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Devanagari (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/devanagari_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4052817 | `6f3944564174a5759df99bc0c504a2badf6ee217216a6ed4b535193270624e2e` |
| `korean_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Korean (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 6851551 | `93985ff1285abbdc17a8e75d4d6091787e9d73956b16129234ea02d89b60bb8a` |
| `th_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Thai (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/th_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4041945 | `fc51d1ebc5994143849e35e7cfef560997ccffa544864460a2514959afec2a22` |
| `el_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Greek (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/el_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4000109 | `e49542c94b081cf33dc41605b016a529d5182b2d0bff087145e698cc7d6fabd8` |
| `ta_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Tamil (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/ta_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4039255 | `a7518827c4c2da1cc2e368b9d97c6ce8339f288abc5047bb1bf21ba033904fa1` |
| `te_PP-OCRv5_mobile_rec.mlpackage.zip` | Text reader: Telugu (PP-OCRv5 mobile rec) | PaddleOCR by PaddlePaddle, https://huggingface.co/PaddlePaddle/te_PP-OCRv5_mobile_rec_onnx | Apache-2.0 | [LICENSES/PaddleOCR-Apache-2.0.txt](LICENSES/PaddleOCR-Apache-2.0.txt) | 4045881 | `352793e009f93448d6d0802a923333bca89238c12ea47618b7779bb5419aed74` |

## Changes made during conversion

- **Larger corner model (DocAligner FastViT-SA24)**: ONNX converted to Core ML FP16.
- **Page flattening (UVDoc)**: PyTorch weights converted to Core ML FP16; outputs the 45x31 unwarp grid.
- **Shadow removal (DocShadow-SD7K)**: Converted to Core ML FP16 at 768x768; the four bicubic resizes in the SPP module were replaced by bilinear resizes.
- **Text finder (PP-OCRv5 mobile det)**: Converted to Core ML FP16 at a fixed 736x736 input.
- **Moire detector (ViT-small)**: Converted to Core ML FP16 at 224x224.
- **Text readers**: converted to Core ML FP16 at a fixed 1x3x48x320 input; BatchNorm layers folded.

## Download

Assets are attached to the [models-v1 release](https://github.com/Hellsbutt/scan-studio-models/releases/tag/models-v1):

`https://github.com/Hellsbutt/scan-studio-models/releases/download/models-v1/<file>`

Made by Bright.

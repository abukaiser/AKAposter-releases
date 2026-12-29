# Models

`isnet-1.onnx` finds the main subject of a picture. AKAposter downloads it once, when the background remover is first used, and then runs it on the phone. Pictures are never uploaded.

- Model: IS-Net (general use) from [DIS](https://github.com/xuebinqin/DIS) by Xuebin Qin and others, Apache License 2.0
- ONNX conversion: [imgly/isnet-general-onnx](https://huggingface.co/imgly/isnet-general-onnx), MIT
- Changed for AKAposter: weights stored as 8-bit integers per channel (`tool/shrink_model.py`), which makes the file half as large

SHA-256: `ebafe539976fd0ca61c5aeb83477d277c2d0fa600858690b5d1b74b66029f9fa`. A file that is in use is never changed: a new model gets a new name.

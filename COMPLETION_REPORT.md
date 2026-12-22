# Completion report

## Results

| Model | Accuracy | Precision | Recall | F1 | Parameters | Size (MB) | Training (min) | Time/image, same CPU (ms) |
|---|---|---|---|---|---|---|---|---|
| ResNet50 | 89.97% | 0.9008 | 0.8997 | 0.8975 | 23,520,326 | 90.0 | 92.7 | 65 |
| MobileNetV2* | 89.71% | 0.8997 | 0.8971 | 0.8973 | 2,231,558 | 8.7 | 12.2 | 17 |
| DenseNet121 | 88.92% | 0.8920 | 0.8892 | 0.8883 | 6,960,006 | 27.1 | 89.6 | 56 |
| VGG16 | 82.32% | 0.8348 | 0.8232 | 0.8209 | 134,285,126 | 512.3 | 203.9 | 140 |
| EfficientNetB0 | 82.06% | 0.8314 | 0.8206 | 0.8197 | 4,015,234 | 15.6 | 31.2 | 24 |
| InceptionV3 | 75.20% | 0.7492 | 0.7520 | 0.7441 | 24,360,172 | 93.3 | 976.4 | 83 |
| Custom CNN | 51.98% | 0.5246 | 0.5198 | 0.4811 | 94,022 | 0.4 | 23.2 | 11 |
| MLP Baseline* | 49.60% | 0.5098 | 0.4960 | 0.4797 | 6,426,374 | 24.5 | 0.7 | 1 |

Precision, recall and F1 are weighted by class size. * = new run on another computer, so its training time cannot be compared with the others. InceptionV3 uses 299x299 images, the others 224x224. Its training time contains 896 minutes for 5 fine-tuning epochs, which suggests the laptop slept. Full table, macro F1, charts and trade-offs: notebook 09.

**ResNet50 is most accurate by one image; MobileNetV2 is the best to deploy** (10 times smaller, about 4 times faster).

## Requirements checklist

| Requirement | Implemented | Tested | Remarks |
|---|---|---|---|
| Eight models trained and evaluated | Yes | Yes | The MLP did not exist; added in notebook 08 |
| Feature extraction + fine-tuning, six pretrained models | Yes | Yes | MobileNetV2 had no fine-tuning; added in notebook 02 |
| Metrics and confusion matrix for all | Yes | Yes | Recomputed from confusion matrices where available |
| Parameters, size, training and inference time | Yes | Yes | The original notebooks never measured Custom CNN inference time; measured here |
| OpenCV technique with side-by-side images | Yes | Yes | CLAHE and Canny, end of notebook 01 |
| VGG16 completed | Results: yes. Weights: **no** | Yes | All metrics were in notebook 06. No checkpoint was supplied |
| Final comparison, charts, trade-offs | Yes | Yes | Notebook 09 |
| Bonus 1, webcam | Yes | Partly | Video file only; no camera available |
| Bonus 2, ONNX / quantization | Yes | Yes | On MobileNetV2; ResNet50 needs its checkpoint |
| Bonus 3, FastAPI | Yes | Yes | |
| Bonus 4, frontend | Yes | Yes | |
| Relative paths, CPU only | Yes | Yes | New code only; notebooks 02 to 05 and 07 still read the saved Windows paths |

Splits and class order are unchanged: all 2,524 entries were matched to image files.

## Incomplete, and why

1. **Original weights are missing** for ResNet50, DenseNet121, EfficientNetB0, VGG16 and InceptionV3, so these five cannot be selected in the apps. The ZIP contained no `.pth` file (they are excluded by `.gitignore`). The notebooks saved them on the computer of user `mohwl`. See RUN_ON_WINDOWS.md for where to put them.
2. **ResNet50 to ONNX** is not done, for the same reason.
3. **Webcam with a real camera, and everything on Windows**, is untested. Installing was checked only by confirming that Windows packages exist for the pinned versions.
4. **The requirements PDF was not in the upload.** Only the written task description could be checked.

## Things to know about the existing notebooks

- **Two VGG16 results exist.** `models/` (82.32%) matches notebook 06 and is used. The files in the project root (81.53%) come from another run. Both were kept.
- **Notebooks 02 and 03 cannot be run from top to bottom as supplied.** In 02, cell 4 is empty (it loaded the model). In 03, `train_transform` is never defined. Their saved results are intact and the cells were left unchanged. The added section in 02 runs on its own, starting at its heading.
- **MobileNetV2 fine-tuning started from other ImageNet weights** than the original run (same network), because the torchvision download was not reachable.
- `.gitignore` excludes `models/*.pth` and `data/raw/`. If you submit through GitHub, the weights will be missing there again.

## Files

**Modified (3):** `notebooks/01_...ipynb` (OpenCV and Custom CNN repeat run added at the end), `notebooks/02_MobileNetV2.ipynb` (fine-tuning added at the end), `requirements.txt` (was empty). No existing cell was changed. The untouched original is `original_backup/original_project.zip`.

**Created**

| Location | Contents |
|---|---|
| `apps/` | `webcam.py`, `api.py`, `frontend.py`, `__init__.py` |
| `waste_classifier/` | Shared code: `config`, `models`, `preprocessing`, `predictor`, `data`, `training`, `__init__` |
| `scripts/` | `export_onnx.py`, `collect_results.py`, `prepare_dataset.py` |
| `notebooks/` | `08_MLP_Baseline`, `09_Final_Model_Comparison`, `10_ONNX_Export_and_Quantization` |
| `models/` | `mlp_baseline.pth`, `custom_cnn_rerun.pth`, `mobilenet_v2_feature_extraction.pth`, `mobilenet_v2_finetuned.pth`, `pretrained/mobilenet_v2_imagenet_backbone.pth`, `onnx/mobilenet_v2.onnx`, `onnx/mobilenet_v2_int8.onnx` |
| `results/` | Comparison tables, reports, confusion matrices, charts in `figures/` |
| `tests/` | `test_project.py` (30 tests) |
| `docs/` | This report, `RUN_ON_WINDOWS.md`, `testing/` (four bonus reports) |
| `data/raw/` | The dataset, with notebook 01's duplicate corrections applied |
| `original_backup/` | The ZIP as supplied |

**Third-party material:** images from TrashNet by Gary Thung and Mindy Yang (MIT licence), the same images as the Kaggle dataset. ImageNet weights from `d-li14/mobilenetv2.pytorch` (Apache-2.0).

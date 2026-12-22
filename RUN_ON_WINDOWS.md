# Running the project on Windows with VS Code

Needs Python 3.12 or 3.13 (64-bit, from python.org) and about 3 GB of free disk space. No GPU needed.

## Set up (once)

1. Extract the ZIP to a short path such as `C:\waste`.
2. In VS Code: **File > Open Folder** and choose the folder that contains `requirements.txt`.
3. Open **Terminal > New Terminal** and run these one at a time:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If activation is blocked, run `Set-ExecutionPolicy -Scope Process Bypass` and activate again. For Python 3.13 use `py -3.13`.

Run every command below from this same folder, with `(.venv)` showing at the start of the line.

## Launch

**Webcam**
```powershell
python -m apps.webcam
```
Press **Q** or **Esc**, or close the window, to stop. Second camera: add `--source 1`. Faster model: add `--model mobilenet_v2_int8`.

**API** (terminal 1, leave it running)
```powershell
python -m uvicorn apps.api:app --port 8000
```
Open http://127.0.0.1:8000/docs

**Frontend** (terminal 2, activate `.venv` there too)
```powershell
python -m streamlit run apps/frontend.py
```
Open http://localhost:8501. The API must be running.

**Notebooks:** open one from `notebooks/`, press **Select Kernel** and choose `.venv`.

**Tests**
```powershell
python -m pytest tests -v
```

## Adding the team's original weights

Copy the files below from the computer where the models were trained into `models/`, then restart the API. The model appears in the API, frontend and webcam app by itself. Each must be a single file; a *folder* named `something.pth` is not a checkpoint.

| Model | File |
|---|---|
| ResNet50 | `resnet50_finetuned.pth` (about 90 MB) |
| DenseNet121 | `densenet121_finetuned.pth` (about 27 MB) |
| EfficientNetB0 | `efficientnet_b0_finetuned.pth` (about 16 MB) |
| VGG16 | `vgg16_finetuned.pth` (about 512 MB) |
| InceptionV3 | `inceptionv3_finetuned.pth` (about 93 MB) |
| Custom CNN, optional | `custom_cnn.pth` |

With ResNet50 in place, finish its conversion with:
```powershell
python scripts/export_onnx.py --model resnet50
```

## Problems

| Message | Fix |
|---|---|
| `No module named apps` | The terminal is in the wrong folder. Go to the one containing `requirements.txt`. |
| Camera could not be opened | Close Teams, Zoom or browser tabs using it. Check Settings > Privacy & security > Camera. |
| Prediction server is not answering | Start the API in the other terminal. |
| Port 8000 already in use | Use `--port 8001`, and before starting the frontend run `$env:WASTE_API_URL="http://127.0.0.1:8001"`. |

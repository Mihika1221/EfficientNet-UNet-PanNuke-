# PanNuke Histopathology Segmentation with EfficientNet-U-Net

A PyTorch notebook project for segmenting nuclei in PanNuke histopathology images. The main notebook builds a binary segmentation pipeline with a U-Net decoder and an ImageNet-pretrained EfficientNet-B4 encoder, then trains and evaluates it on PanNuke.

This repository is the EfficientNet-B4 implementation from a broader PanNuke model study. That study also compared EfficientNet-B0 and B4 U-Net encoders and adapted Hover-Net for instance and nuclear-type targets. The alternative-model experiments are documented in the companion [PanNuke segmentation notebooks](https://github.com/Mihika1221/Pannuke_Segmentation); this repository focuses on the EfficientNet-B4 workflow.

## Results

The repository's existing GitHub README reports approximately **0.77 Dice** for its EfficientNet-B4 U-Net three-fold experiment. The newly added B0 notebook contains a separate run: it trains on a 1,500-image subset per training fold for 20 epochs, then reports **0.7646 Dice** on the inspected validation batch and **0.5915 IoU** over the final validation fold. These notebook metrics use different evaluation scopes and should not be compared as if they came from the same calculation.

The resume's broader comparison reports the following results across **7,901 PanNuke patches**:

| U-Net encoder | Dice | IoU |
|---|---:|---:|
| EfficientNet-B0 | 0.773 | 0.590 |
| EfficientNet-B4 | 0.803 | 0.737 |

A later B4 validation experiment reported a Dice score of **0.84**. This is a separate follow-up result. Scores can vary with the data split, preprocessing, training setup, and hardware. The added B0 notebook also contains an earlier intermediate IoU output of `8.209`; that value is outside the valid 0-1 range, so it is not reported here. The later IoU calculation in the notebook reports `0.5915`.

## What the notebook does

- Loads the three PanNuke folds from the `RationAI/PanNuke` Hugging Face dataset.
- Combines instance annotations into a binary nuclei foreground mask for semantic segmentation.
- Applies image normalization and Albumentations transforms, including horizontal/vertical flips, rotations, and color jitter.
- Uses `segmentation_models_pytorch` to create a U-Net with an EfficientNet-B4 encoder initialized from ImageNet weights.
- Trains with a combined binary cross-entropy and Dice loss.
- Evaluates predictions with Dice and IoU and plots input images, ground-truth masks, and predicted masks.
- Includes a three-fold training/evaluation workflow in the notebook.

The wider study also adapted Hover-Net to PanNuke instance and nuclear-type annotations. That is a separate experiment from the binary EfficientNet U-Net notebooks in this repository.

## Example predictions

The `output/` folder contains sample visualizations from the notebook.

| Sample 1 | Sample 2 | Sample 3 |
|---|---|---|
| ![Segmentation example 1](output/sample%201.png) | ![Segmentation example 2](output/sample%202.png) | ![Segmentation example 3](output/sample%203.png) |

## Run the notebook

### Requirements

- Python 3.10 or newer
- Internet access to download the PanNuke dataset and pretrained weights
- A CUDA-capable GPU is recommended for practical training time; CPU execution may be slow

### Setup

```bash
git clone https://github.com/Mihika1221/EfficientNet-UNet-PanNuke-.git
cd EfficientNet-UNet-PanNuke-
python -m venv .venv
```

Activate the environment and install dependencies:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install jupyter
```

```bash
# macOS or Linux
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyter
```

Start Jupyter and open either notebook:

```bash
jupyter notebook
```

Open `main.ipynb` for the EfficientNet-B4 pipeline or `notebooks/efficientnet_b0_experiment.ipynb` for the attached EfficientNet-B0 experiment. Run cells from top to bottom. Both load PanNuke and pretrained encoder weights, so the first run requires internet access and disk space for the dataset. Training uses CUDA when available; CPU training may be slow.

## Model and training setup

| Component | Configuration |
|---|---|
| Dataset | PanNuke, 7,901 image patches across three folds |
| Task in this repo | Binary nuclei foreground segmentation |
| Architectures in this repo | U-Net with EfficientNet-B4 (`main.ipynb`) and EfficientNet-B0 (`notebooks/efficientnet_b0_experiment.ipynb`) |
| Encoder initialization | ImageNet pretrained weights |
| Input | 3-channel histopathology image |
| Output | One foreground mask channel |
| Loss | 0.5 × binary cross-entropy + 0.5 × Dice loss |
| Optimizer | AdamW, learning rate `1e-4` |
| Evaluation | Dice score and intersection over union (IoU) |

PanNuke includes instance and category annotations. This notebook merges instance masks into a binary foreground mask; it does not produce the full multi-class nuclear-type segmentation output.

## Repository contents

```text
EfficientNet-UNet-PanNuke-/
├── main.ipynb                         # EfficientNet-B4, three-fold workflow
├── notebooks/
│   └── efficientnet_b0_experiment.ipynb # Added B0 experiment from the supplied notebook
├── output/                            # Example prediction visualizations
├── requirements.txt                  # Python dependencies
└── README.md
```

## Related work

- [PanNuke Segmentation notebooks](https://github.com/Mihika1221/Pannuke_Segmentation) — related experiments with alternative segmentation approaches.
- [PanNuke dataset on Hugging Face](https://huggingface.co/datasets/RationAI/PanNuke)

# 3D Brain Tumor Segmentation

Segments brain tumors in 3D MRI scans from the **BraTS 2024** glioma dataset, using a U-Net with KAN-inspired blocks in TensorFlow/Keras.

## Model

- **Input:** 128 × 128 × 128 volumes with 3 channels (T2-FLAIR, T1 with contrast, T2-weighted)
- **Output:** 4 classes per voxel
- **Architecture:** 3D U-Net in which some convolution stages are replaced by blocks inspired by Kolmogorov–Arnold Networks. The blocks use dense layers with normalization, not learnable spline functions.
- **Loss:** Dice loss combined with categorical focal loss
- **Metrics:** accuracy and IoU
- **Training:** Adam, learning rate 0.0001, batch size 4, 100 epochs

Trained weights and scores are not included in this repository.

## Files

| File | Purpose |
|---|---|
| `Download.py` | Downloads the dataset from Synapse |
| `DATA.ipynb` | Scales, combines, crops and saves the scans as `.npy` files |
| `NP.ipynb` | Views the processed scans and masks |
| `main.ipynb` | Defines, trains and evaluates the model |
| `unet_model.py` | Standalone draft of the model. `main.ipynb` uses its own version. |

## Setup

```bash
git clone https://github.com/Aryansukhadia/Brain-Tumor-.git
cd Brain-Tumor-
pip install -r requirements.txt
pip install synapseclient notebook
```

Training on 3D volumes needs a GPU with plenty of memory.

## Steps

1. **Get the data.** Create a [Synapse](https://www.synapse.org/) account, request access to BraTS 2024 and create an access token. Paste it into `Download.py` on your computer and run the script. Do not commit the token.
2. **Update the paths.** The notebooks contain absolute paths from the original computers.
3. **Prepare the data** with `DATA.ipynb`. It shows the steps for one example scan, so repeat them for each scan you want to train on. `main.ipynb` expects one-hot encoded masks with 4 classes, in these folders:

   ```
   NPYcombined/        Training images
   NPYmask/            Training masks
   Validation/image/   Validation images
   Validation/mask/    Validation masks
   ```

4. **Check the result** with `NP.ipynb`.
5. **Train and evaluate** with `main.ipynb`. Training saves `brats_2.h5`, while the evaluation cells load `brats_1.h5`, so change the file name to match your model.

This is a student project and is not for medical use.

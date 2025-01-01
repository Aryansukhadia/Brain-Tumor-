# Brain Tumor Segmentation Model with UNet  

This repository implements a brain tumor segmentation model using the UNet architecture. The model is designed to detect and segment tumor regions from MRI scans.  

## Dataset  

The dataset can be downloaded from [Synapse](https://www.synapse.org/). It includes:  
- Ground Truth Segmentation File  
- T2F (T2-Flair)  
- T1C (T1-Weighted with Contrast)  
- T1N (T1-Weighted without Contrast)  
- T2W (T2-Weighted)  

## Steps to Use  

### 1. Download the Dataset  
- Obtain the dataset from Synapse and verify the required files are included.  

### 2. Prepare the Data  
- Update file paths in the code to align with your system.  
- Run `data_init.ipynb` to:  
  - Visualize brain tumor images.  
  - Save masks and combined MRI files.  
  - Output folders:  
    - `NPYcombined`  
    - `NPYmasked`  

### 3. View Processed Data  
- Use `NPYviewer.ipynb` to inspect combined and masked NPY files.  

### 4. Train the Model  
- Execute `main.ipynb` to train the UNet model and evaluate predictions.  

### Optional: Automate Dataset Download  
- Use `downloader.py` to download the BRATS dataset:  
  1. Log in to [Synapse.org](https://www.synapse.org/).  
  2. Generate an authToken and add it to `downloader.py`.  
  3. Run the script to fetch the dataset.  

## Repository Structure  

- `data_init.ipynb`: Prepares and visualizes the data.  
- `NPYviewer.ipynb`: Views processed combined and masked NPY files.  
- `main.ipynb`: Trains the model and generates predictions.  
- `downloader.py`: Script to download the dataset from Synapse.org.  

## Installation  

Install dependencies using:  
```bash  
pip install -r requirements.txt  

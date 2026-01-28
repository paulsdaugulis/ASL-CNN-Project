## ASL-Net: Convolutional Neural Network for American Sign Language Recognition

**Authors:**
Pauls Daugulis, Vsevolod Salik

**Key Features:**
* **Framework:** PyTorch (`torch`, `torchvision`)
* **Architecture:** Custom Modular CNN (Subclassed `nn.Module`)
* **Experiment Tracking:** Weights & Biases (WandB)


---

## Environment & Hardware Requirements

### **Recommended Platform: Google Colab**
This notebook was developed and optimized for Google Colab. It is **recommended** to run it there to ensure environment compatibility.

### **GPU Specification**
* **Runtime Type:** GPU
* **GPU Class:** **L4**

### **Dependencies**
* `torch`
* `torchvision`
* `wandb` (for logging)
* `scikit-learn`
* `tqdm`
* `matplotlib` & `seaborn`

---

## Dataset Setup

### **Google Drive Structure**
The project relies on mounting Google Drive to access datasets. You must organize your data in the following structure on your Drive:

```text
/content/drive/MyDrive/CNN datasets/
│
├── ASL_Dataset1.zip          
├── asl_dataset.zip           
├── mydataset.zip             
├── combine_asl_dataset.zip   
└── Gesture Image Data.zip    # VALIDATION/TEST Domain (unseen during training)
```
### Accessing the Data
----------------------

[https://drive.google.com/drive/folders/1j7M976jfrQjBKCsKFKFUEwpx1c3AjHd6]
(Note: Ensure the folder `CNN datasets` exists in the root of your `MyDrive` and contains the 5 zip files listed above.)

* * * * *

### Data Loading 
-------------------------

The `load_and_split_data` function automatically handles:

-   **Unzipping:** Files are extracted to the local Colab environment (`/content/`) for speed.

-   **Merging:** Datasets 1, 2, 4, and 5 are concatenated to form the **Training Set**.

-   **Domain Split:** Dataset 3 (Gesture Image Data) is reserved exclusively for **Validation (2/3)** and **Testing (1/3)**.

* * * * *

### Configuration (CONFIG)
-------------------------

The project uses a centralized `CONFIG` dictionary to manage hyperparameters and normalization constants for EXPERIMENTS. Review this cell carefully before running.
```
CONFIG = {
    "num_classes": len(target_classes_list),
    "target_classes": target_classes_list,
    "batch_size": 256,
    "learning_rate": 0.001,
    "epochs": 12,
    "image_size": 96,
    "device": "cuda" if torch.cuda.is_available() else "cpu",
    # ImageNet Normalization Stats
    "mean": [0.485, 0.456, 0.406],
    "std":  [0.229, 0.224, 0.225],

    # Experiment Controls
    "augmentation": "tier1",         # Options: tier1, tier2, tier3 from weaker to stronger
    "model": "tier1",                # Options: tier1 (Custom), tier2 (Simpler)
    "wdecay_lsmoothing": True       # Options: True/False for more regularization (weidht decay, label smoothing)
}
```

How to Run
----------

1.  **Open the Notebook**\
    Upload `project2_v4.ipynb` to Google Colab.

2.  **Mount Drive**\
    Run the first cell to mount your Google Drive:

    `from google.colab import drive
    drive.mount('/content/drive')`

3.  **Unzip Data**\
    Run the unzipping cell. 

4.  **Login to WandB**

    -   The notebook will prompt you for your Weights & Biases API key.


5.  **Execute Experiments**

    -   The notebook loops through an `experiments` list (e.g., `Exp01`, `Exp02`...).

    -   It will automatically train, validate, and save the best model for each experiment.

6.  **Create Final Model**

    - Choose the best model from experiments and execute final training. Evaluate it by running the model on test Set and see the final Accuracy and confusion Matrix





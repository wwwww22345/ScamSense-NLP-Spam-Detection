
# ScamSense: NLP SMS Spam Detection

ScamSense is an NLP project that compares **TF-IDF + Linear SVM** and **DistilBERT** for SMS spam detection. It also investigates how manipulative language, such as urgency, threats, rewards, authority, and polite or professional expressions, affects classification.

## Team Members and Their Roles

- **Tayma Aldobas:** Dataset preparation and SVM model
- **Nora Faisal Alqahtani:** DistilBERT model and interactive demo
- **Wejdan Kadhem:** Model comparison and error analysis

## Project Notebooks

The project consists of four separate Jupyter notebooks:

| Notebook | Purpose |
|---|---|
| `ScamSense_SVM.ipynb` | Data preprocessing, TF-IDF + Linear SVM training, and evaluation |
| `ScamSense_DistilBERT.ipynb` | DistilBERT fine-tuning and evaluation |
| `ScamSense_Analysis.ipynb` | Model comparison, manipulation categories, and error analysis |
| `ScamSense_Model_Demo.ipynb` | Interactive SMS classification using both trained models |

## Dataset

The project uses the [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).

After cleaning and removing duplicates, **5,158 messages** were split into:

| Split | Messages |
|---|---:|
| Training (70%) | 3,610 |
| Development (15%) | 774 |
| Testing (15%) | 774 |

A challenge subset of **167 messages** was manually annotated for manipulative language analysis.

This subset is part of the test set, not an independent dataset.

## Results

### Full Test Set (774 Messages)

| Metric | SVM | DistilBERT |
|---|---:|---:|
| Accuracy | 98.84% | 99.10% |
| Macro-F1 | 97.29% | 97.87% |

### Challenge Subset (167 Messages)

| Metric | SVM | DistilBERT |
|---|---:|---:|
| Accuracy | 97.60% | 98.20% |
| Macro-F1 | 97.53% | 98.15% |

DistilBERT slightly outperformed SVM on both evaluation sets. 

## Project Folder Organization

## Note

Some large files, including trained model weights and generated results, are stored in the shared Google Drive project folder rather than the GitHub repository.

The notebooks and supporting files should be used together to reproduce the experiments and run the interactive demo.

The project files are available in the [Google Drive Project Folder](https://drive.google.com/drive/folders/1HjW8WepDqxqfraL0hPl2dSxh--JydDHC).

The Drive contains: 
```text
Group3_Project/
└── Source_Code_And_Supporting_Files/
    ├── Notebooks/
    │   ├── ScamSense_SVM.ipynb
    │   ├── ScamSense_DistilBERT.ipynb
    │   ├── ScamSense_Analysis.ipynb
    │   └── ScamSense_Model_Demo.ipynb
    ├── Data/
    ├── SVM_Results/
    └── DistilBERT_Results/
```

The supporting folders contain the required datasets, saved models, predictions, and evaluation results.

For this repository structure:
```text
ScamSense-NLP-Spam-Detection/
├── README.md
└── Notebooks/
    ├── ScamSense_SVM.ipynb
    ├── ScamSense_DistilBERT.ipynb
    ├── ScamSense_Analysis.ipynb
    └── ScamSense_Model_Demo.ipynb
```

The `Notebooks` folder contains the implementation, training, evaluation, analysis, and interactive demonstration code.

## Requirements and Package Versions

**Environment:** Python in Google Colab.

The following package versions were recorded during the execution of `ScamSense_DistilBERT.ipynb`:

| Package | Version |
|---|---|
| PyTorch | `2.14.1+cu130` |
| Transformers | `5.24.1` |
| Scikit-learn | `1.9.1` |
| joblib | `1.6.0` |
| Pandas | `2.2.3` |
 safetensors | `0.8.0` |
| NumPy | `2.4.6` |
| Matplotlib | `3.10.0` |
| Seaborn | `0.13.2` |


## How to Run

### 1. Set Up Google Colab

1. Open the Google Drive project folder.
2. Place the `Group3_Project` folder in **My Drive**, if necessary.
3. Open the required notebook in Google Colab.
4. Connect to a runtime.
5. Mount Google Drive when prompted.

The notebooks use the following project directory:

```python
PROJECT_DIR = "/content/drive/MyDrive/Group3_Project/Source_Code_And_Supporting_Files"
```

If the project is stored elsewhere, update `PROJECT_DIR` to match its actual location.

### 2. Interactive SMS Detection

To test ScamSense without retraining:

1. Open `ScamSense_Model_Demo.ipynb`.
2. Run the setup and model-loading cells.
3. Enter an English SMS message in the interactive detection cell.
4. Predictions from both trained models will be shown: **Spam** or **Not Spam**.

### 3. Training and Evaluation

To reproduce the experiments:

1. Run `ScamSense_SVM.ipynb` for SVM training and evaluation.
2. Run `ScamSense_DistilBERT.ipynb` for DistilBERT fine-tuning and evaluation.
3. Run `ScamSense_Analysis.ipynb` for model comparison and error analysis.

The notebooks use the provided datasets and supporting files.

Training DistilBERT is more efficient with GPU acceleration.

## Sources and Credits

- [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)
- [DistilBERT Pretrained Model](https://huggingface.co/distilbert/distilbert-base-uncased)
- [Scikit-learn](https://scikit-learn.org/)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)

The project uses existing NLP libraries and pretrained model weights. Academic references and the AI-assistance disclosure are provided in the project report.



# ScamSense-NLP-Spam-Detection

ScamSense is an NLP project that compares **TF-IDF + Linear SVM** and **DistilBERT** for SMS spam detection. It also investigates how manipulative language, such as urgency, threats, rewards, authority, and polite persuasion, affects classification.

## Team Members and their roles
- **Tayma:** SVM model and dataset preparation
- **Nora Faisal Alqahtani:** DistilBERT model
- **Wejdan:** Model comparison and error analysis

## Notebooks
- `ScamSense_SVM.ipynb` — SVM training and evaluation
- `ScamSense_DistilBERT.ipynb` — DistilBERT fine-tuning and evaluation
- `ScamSense_Analysis.ipynb` — Model comparison and error analysis
- `ScamSense_Model_Demo.ipynb` — Predictions on new SMS messages

## Dataset
The project uses the [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).

After cleaning and removing duplicates, **5,158 messages** were split into:

| Split | Messages |
|---|---:|
| Training (70%) | 3,610 |
| Development (15%) | 774 |
| Testing (15%) | 774 |

An additional **167-message challenge subset** was manually annotated for manipulative language analysis.

## Results

Performance on the 774-message test set:

| Metric | SVM | DistilBERT |
|---|---:|---:|
| Accuracy | 98.84% | 99.10% |
| Macro-F1 | 97.29% | 97.87% |

Performance on 167 manually annotated messages containing selected manipulative-language patterns:

| Metric | SVM | DistilBERT |
|---|---:|---:|
| Accuracy | 97.60% | 98.20% |
| Macro-F1 | 97.53% | 98.15% |

## How to Run
1. Open the notebooks in **Google Colab**.
2. The notebooks read the shared project folder from Google Drive (/content/drive/MyDrive/ScamSense NLP Project).
3. Run the SVM or DistilBERT notebook for training and evaluation.
4. Run `ScamSense_Model_Demo.ipynb` to classify messages using saved models.
5. Run `ScamSense_Analysis.ipynb` to compare results and analyze classification errors.

## Note 
Some large files, including trained model weights and generated results, were not included in this repository due to GitHub's file size limits. The repository contains the notebooks and essential datasets, while the remaining files are stored in Google Drive.

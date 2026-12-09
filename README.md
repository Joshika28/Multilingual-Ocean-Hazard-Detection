\# Multilingual Ocean Hazard Detection using mBERT



\## Project Overview



This project implements a multilingual text classification model using \*\*Multilingual BERT (mBERT)\*\* to identify potential ocean-related hazard reports in English, Hindi and Tamil.



The model classifies text into two categories:



\- \*\*1 – Hazard:\*\* Text describing a potential ocean or coastal hazard.

\- \*\*0 – Not a Hazard:\*\* General text that does not indicate an ocean-related hazard.



The goal is to support the initial screening of citizen reports and help identify potentially important hazard-related information.



\## Technologies Used



\- Python

\- Google Colab

\- PyTorch

\- Hugging Face Transformers

\- Multilingual BERT (`google-bert/bert-base-multilingual-cased`)

\- Pandas

\- Scikit-learn



\## Model Architecture



The project uses the pretrained Multilingual BERT (mBERT) model.



The pretrained model is fine-tuned for binary sequence classification using a classification layer with two output classes.



It supports text in multiple languages, including English, Hindi and Tamil.



\## Dataset



The dataset contains 400 synthetically generated text samples:



| Language | Samples |

|---|---:|

| English | 200 |

| Hindi | 100 |

| Tamil | 100 |

| \*\*Total\*\* | \*\*400\*\* |



The dataset contains the following columns:



\- `text` – The input sentence.

\- `language` – Language of the sentence.

\- `label` – Binary classification label (0 or 1).

\- `hazard\_type` – Category of the potential hazard.



Potential hazard examples include oil spills, marine pollution, coastal flooding, cyclones and other ocean-related incidents.



\*\*Note:\*\* The dataset is synthetically generated and is intended for preliminary experimentation.



\## Methodology



1\. Loaded and combined the English, Hindi and Tamil datasets.

2\. Performed basic data inspection and preprocessing.

3\. Split the dataset into training and validation sets using an 80:20 split.

4\. Tokenized text using the pretrained mBERT tokenizer.

5\. Converted tokenized inputs into PyTorch datasets.

6\. Fine-tuned mBERT for binary text classification.

7\. Evaluated the model using accuracy, precision, recall, F1-score and a confusion matrix.

8\. Tested predictions using sample sentences in all three languages.



\## Training Configuration



\- Model: `google-bert/bert-base-multilingual-cased`

\- Training samples: 320

\- Validation samples: 80

\- Epochs: 3

\- Training batch size: 8

\- Evaluation batch size: 8

\- Learning rate: 2e-5

\- Maximum sequence length: 128



\## Evaluation Results



The model achieved the following preliminary validation results:



| Metric | Score |

|---|---:|

| Accuracy | 96.25% |

| Precision (macro average) | 0.97 |

| Recall (macro average) | 0.96 |

| F1-score (macro average) | 0.96 |



The confusion matrix was:



```text

\[\[37  3]

&#x20;\[ 0 40]]

```



These results are based on a small synthetic dataset. They should not be interpreted as evidence of real-world detection accuracy.



\## Project Structure



```text

Multilingual-Ocean-Hazard-Detection/

│

├── dataset/

│   ├── ocean\_hazard\_english\_synthetic.csv

│   ├── ocean\_hazard\_hindi\_synthetic.csv

│   └── ocean\_hazard\_tamil\_synthetic.csv

│

├── notebook/

│   └── Multilingual\_BERT\_Ocean\_Hazard\_Detection.ipynb

│

├── README.md

├── requirements.txt

└── .gitignore

```



\## Limitations and Future Improvements



\- The current dataset is relatively small and synthetically generated.

\- Hindi and Tamil samples require validation by fluent speakers.

\- The model performs binary classification and does not currently predict individual hazard categories.

\- Further testing on real-world ocean hazard reports is required.

\- Future improvements include expanding the dataset, improving multilingual evaluation and integrating the model into a larger hazard-reporting platform.



\## Important Note



This model is intended as a preliminary hazard-screening aid. Its predictions do not confirm that an incident has occurred. Human verification is necessary before treating a report as a real hazard.


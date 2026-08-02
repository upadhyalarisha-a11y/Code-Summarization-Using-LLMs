# Code Summarization and Documentation using LLMs

## Overview

This project demonstrates how a Large Language Model (LLM) can be fine-tuned to automatically generate concise documentation and summaries for Python source code.

The objective is to learn how transformer-based language models understand source code and generate meaningful natural language descriptions that improve code readability and maintenance.

---

## Problem Statement

Fine-tune a pre-trained language model to automatically generate clear, concise documentation and inline comments for complex legacy codebases.

---

## Dataset

**Dataset Used:** CodeSearchNet (Python)

The dataset contains thousands of Python functions along with their corresponding documentation strings (docstrings). These code-summary pairs are used to train the model to generate documentation automatically.

---

## Model Used

**Model:** Salesforce CodeT5 Small

CodeT5 is a transformer-based encoder-decoder model specifically designed for source code understanding and generation tasks.

---

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Acquisition

- Loaded the CodeSearchNet dataset
- Selected the Python programming language subset

### 2. Data Preprocessing

- Converted dataset into Pandas DataFrames
- Selected only the required columns
- Removed missing values
- Renamed columns for easier processing

### 3. Model Preparation

- Loaded the pre-trained CodeT5 model
- Loaded the tokenizer
- Tokenized source code and summaries

### 4. Fine-Tuning

- Prepared training and validation datasets
- Configured training parameters
- Fine-tuned the CodeT5 model

### 5. Evaluation

- Evaluated the trained model
- Generated summaries for unseen code snippets
- Saved generated predictions

---

## Project Structure

```
Code Summarization using LLMs
│
├── 1_Data_Acquisition
├── 2_Data_Preprocessing
├── 3_Model_Preparation
├── 4_Fine_Tuning
├── 5_Evaluation
├── models
│   └── codet5_finetuned
├── outputs
│   ├── plots
│   └── predictions
│       └── predictions.csv
├── results
├── code_summarization.ipynb
├── README.md
└── requirements.txt
```

---

## Results

The model successfully generated documentation for Python functions using the fine-tuned CodeT5 model.

The generated summaries are stored in:

```
outputs/predictions/predictions.csv
```

Example:

| Code                          | Generated Summary |
|------  ------------------- ---|--------------------|
| get_vid_from_url()            | Extracts video ID from URL |
| dailymotion_download()        | Downloads Dailymotion videos by URL |
| sina_xml_to_url_list()        | Convert XML to URL List |

---

## Future Improvements

- Train on a larger subset of the dataset
- Increase the number of training epochs
- Evaluate using BLEU and ROUGE scores
- Support multiple programming languages
- Generate inline comments in addition to function summaries

---

## Author

**Name:** Larisha upadhyay

javoc assignment2
GLA University
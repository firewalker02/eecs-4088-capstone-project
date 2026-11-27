# EECS 4088 Capstone Project

This repository contains the notebooks and supporting files for experiments on
the AveriTeC claim-verification dataset, including BERT and LoRA fine-tuning
and explainability analyses.

## Project areas

- `BERT_AveriTec-Experiments/` - BERT baseline and pretrained-model experiments.
- `LoRa-Tuning_AveriTec/` - LoRA fine-tuning experiments.
- `AveriTec_DataSet_Files/` - dataset files and experiment notebooks.
- `New_Research_References_Capstone/` and
  `Research_References_Capstone_Project/` - research references (PDFs are
  excluded from this repository pending redistribution-rights checks).

## Large artifacts

Model checkpoints, training outputs, generated HTML reports, archives, and
files over GitHub's regular Git file-size limit are not tracked here. Keep
those artifacts in suitable external storage. Dataset files that are small
enough to track are included; check the dataset's terms before redistributing
them.

## Notebooks

The notebooks use Python and commonly rely on PyTorch, Hugging Face
Transformers and Datasets, NumPy, and scikit-learn. Install the packages
required by an individual notebook in your Python environment before running
it. Training may require a CUDA-capable GPU and substantial disk space.

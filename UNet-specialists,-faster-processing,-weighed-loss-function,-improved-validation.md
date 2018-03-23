# Overview

### U-Net specialists

### Faster processing

### Weighted loss function

### Improved validation
fixed seed

# Run default experiment
Run command:
```bash
$ neptune login
$ neptune send main.py --worker gcp-gpu-large --environment pytorch-0.2.0-gpu-py3 -- train_evaluate_predict_pipeline --pipeline_name unet_multitask
```
When training is completed, collect Kaggle submit from: `/output/dsb/experiments/submission.csv`.

As an open solution user you can run experiments in two ways:
1. `neptune run` command to compute on your local infrastructure and use Neptune for real time experiments monitoring.
2. `neptune send` command to compute in the cloud. Here you do not have to worry about your local setup, since your experiments will be computed on Google Cloud Platform. As a new Neptune user you receive $100 for GPU.

Let's take a first look at the configuration file `neptune.yaml` (L23):
```python
parameters:
# Cloud Environment
  data_dir:            /public/dsb_2018_data/
  meta_dir:            /public/dsb_2018_data/
  masks_overlayed_dir: /public/dsb_2018_data/masks_overlayed/
  experiment_dir:      /output/dsb/experiments/

# Local Environment
  # data_dir: /path/to/data
  # meta_dir: /path/to/data
  # masks_overlayed_dir: /path/to/data/masks_overlayed
  # experiment_dir: /path/to/work/dir
```

There two environments: cloud and local. Fields are the same:
1. `data_dir` contains data downloaded directly from Kaggle and unzipped.
2. `meta_dir` contains our metadata. You can compute metadata, by running: `neptune run experiment_manager.py -- prepare_metadata`
3. `masks_overlayed_dir` contains masks put together info single image. You can get this by running: `neptune run experiment_manager.py -- prepare_masks`
4. `experiment_dir` your working directory, where pipeline will save results.

In case you want to run experiments locally, make sure you set local environment directories correctly.

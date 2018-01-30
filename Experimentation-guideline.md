# Prerequisites
* Setup is done. Check [Installation page](https://github.com/neptune-ml/data-science-bowl-2018/wiki/Installation) for detailed instructions.


# Run first experiment
Run this command to execute first experiment that trains, evaluates and test U-Net, them generate submit, that can be directly submitted to Kaggle.
```bash
neptune send experiment_manager.py --worker gcp-gpu-medium --config neptune_config.yaml --environment pytorch-0.2.0-gpu-py3 -- train_evaluate_predict_pipeline --pipeline_name unet_pipeline
```

Where:
* `neptune send` -> run in the Google Cloud
* `experiment_manager.py` -> starting point of the experiment, neptune starts execution here
* `--worker gcp-gpu-medium` -> type of worker on the Google Cloud. Check [this table](neptune workers) for more details.
* `--config neptune_config.yaml` -> configuration file, that inform neptune what to do
* `--environment pytorch-0.2.0-gpu-py3` -> initial environment with PyTorch with GPU support and standard data science packages. Remaining packages are defined in the requirements.txt file. Neptune installs them automatically.
* ` -- ` -> after this special sign you can specify scheme of your pipeline
* `train_evaluate_predict_pipeline` -> run everything
* `--pipeline_name unet_pipeline` -> here you put the name of pipeline you want to run.

Alternatively, you can run experiment locally (make sure that directories are defined correctly -- see below):

```bash
neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name unet_pipeline
```
Where:
* `neptune run` -> ou run your experiment on your local infrastructure and observe experiment progress online.
* `experiment_manager.py` -> starting point of the experiment, neptune starts execution here
* ` -- ` -> after this special sign you can specify scheme of your pipeline
* `train_evaluate_predict_pipeline` -> run everything
* `--pipeline_name unet_pipeline` -> here you put the name of pipeline you want to run.


# Initial configuration:
As an open solution user you can run experiments in two ways:
1. `neptune run` command to compute on your local infrastructure and use Neptune for real time experiments monitoring.
2. `neptune send` command to compute in the cloud. Here you do not have to worry about your local setup, since your experiments will be computed on Google Cloud Platform. As a new Neptune user you receive $100 for GPU.

Let's take a first look at the configuration file `neptune_config.yaml` (L23):
```python
parameters:
  # Cloud Environment
  #data_dir:            /public/dsb_2018_data/
  #meta_dir:            /public/dsb_2018_data/
  #masks_overlayed_dir: /public/dsb_2018_data/masks_overlayed/
  #experiment_dir:      /output/dsb/experiments/

  # Local Environment
  data_dir: /mnt/ml-team/dsb_2018/data
  meta_dir: /mnt/ml-team/dsb_2018/files
  masks_overlayed_dir: /mnt/ml-team/dsb_2018/files/masks_overlayed
  experiment_dir: /mnt/ml-team/dsb_2018/kamil/dsb
```

There two environments: cloud and local. Fields are the same:
1. `data_dir` contains data downloaded directly from Kaggle and unzipped.
2. `meta_dir` contains our metadata. You can compute metadata, by running: `neptune run experiment_manager.py -- prepare_metadata`
3. `masks_overlayed_dir` contains masks put together info single image. You can get this by running: `neptune run experiment_manager.py -- prepare_masks`
4. `experiment_dir` your working directory, where pipeline will save results.

In case you want to run experiments locally, make sure you set local environment directories correctly.


# Deeper dive into the code
## core concepts: pipeline and step
Each experiment is expressed as `pipeline`, which is central idea behind open solution. Pipeline consists of `steps` - single pieces of computations, such as model training or postprocessing or ensembling. Each user can defince his/her own steps. Pipeline - when defined - is executed from start to finish, step by step, fully automatically.

Pipelines are defined in the `pipelines.py` file and each has its own name. Once you have your pipeline ready you can execute it using `experiment_manager.py` file. This file collects utilities that make working with pipelines easy. In order to run `unet_pipeline` you execute command like this:
```bash
(cloud) neptune send experiment_manager.py --worker gcp-gpu-medium --config neptune_config.yaml --environment pytorch-0.2.0-gpu-py3 -- train_evaluate_predict_pipeline --pipeline_name unet_pipeline
(local) neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name unet_pipeline
```
Each pipeline accepts parameters. They are encoded as Python dict and are stored in the: `pipeline_config.py`.

As you can see in the `pipeline.py` the same pipeline name - for example `unet_pipeline` - is associated with three entities, that is: unet_pipeline for training, validation and testing. Thanks to this you can manipulate each stage of the experiment independently. Moreover, you can run them separately: `neptune run experiment_manager.py -- train_pipeline --pipeline_name unet_pipeline` or all at once: `neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name unet_pipeline`.

`experiment_manager.py` offers you multiple schemes for running experiments, such as training only or traininig, validation, prediction and Kaggle submit generation. Depending on your needs you may want to try various schemes. `experiment_manager.py` offer following schemes:
* `train_pipeline`
* `evaluate_pipeline`
* `predict_pipeline`
* `train_evaluate_pipeline`
* `evaluate_predict_pipeline`
* `train_evaluate_predict_pipeline`

Additionally, we included two helper routines for metadata and masks generation.
* `prepare_metadata`
    * run with: `neptune run experiment_manager.py -- prepare_metadata`
* `prepare_masks`
    * run with: `neptune run experiment_manager.py -- prepare_masks`


## Experiment as code
We propose code-driven approach to experiments. By this, we mean that your experiment and its configuration is fully defined in the code that is version controlled. Thanks to this, you can associate each experiment with git commit. This gives you control over your experimentation work and enables you to re-run them easily. This feature may be very useful at the later stage of the competition.

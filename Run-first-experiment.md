## Prerequisites
* Setup is done. Check [Installation](https://github.com/neptune-ml/data-science-bowl-2018/wiki/Installation) for detailed instructions.

You can run the code in the cloud using Neptune or locally.

## Run in the cloud using Neptune
Run this command to execute first experiment that trains, evaluates and test U-Net, then generate submit, that can be directly submitted to Kaggle.
```bash
neptune send main.py --worker gcp-gpu-medium --config neptune.yaml --environment pytorch-0.2.0-gpu-py3 -- train_evaluate_predict_pipeline --pipeline_name unet
```

Where:
* `neptune send` -> run in the Google Cloud
* `main.py` -> starting point of the experiment, neptune starts execution here
* `--worker gcp-gpu-medium` -> type of worker on the Google Cloud. Check [Compute Resources section](https://neptune.ml/pricing/) for more details.
* `--config neptune_config.yaml` -> configuration file, that inform neptune what to do
* `--environment pytorch-0.2.0-gpu-py3` -> initial environment with PyTorch with GPU support and standard data science packages. Remaining packages are defined in the requirements.txt file. Neptune installs them automatically.
* ` -- ` -> after this special sign you can specify scheme of your pipeline
* `train_evaluate_predict_pipeline` -> run everything
* `--pipeline_name unet` -> here you put the name of pipeline you want to run.

## Run locally
Alternatively, you can run experiment locally (make sure that directories are defined correctly: see [Initial configuration](Initial-configuration)):

```bash
neptune run main.py -- train_evaluate_predict_pipeline --pipeline_name unet
```
Where:
* `neptune run` -> ou run your experiment on your local infrastructure and observe experiment progress online.
* `main.py` -> starting point of the experiment, neptune starts execution here
* ` -- ` -> after this special sign you can specify scheme of your pipeline
* `train_evaluate_predict_pipeline` -> run everything
* `--pipeline_name unet` -> here you put the name of pipeline you want to run.

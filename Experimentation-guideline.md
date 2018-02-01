# Prerequisites
* Setup is done. Check [Installation](https://github.com/neptune-ml/data-science-bowl-2018/wiki/Installation) for detailed instructions.


# Run first experiment
Run this command to execute first experiment that trains, evaluates and test U-Net, then generate submit, that can be directly submitted to Kaggle.

### run in the Neptune cloud
```bash
neptune send experiment_manager.py --worker gcp-gpu-medium --config neptune.yaml --environment pytorch-0.2.0-gpu-py3 -- train_evaluate_predict_pipeline --pipeline_name unet
```

Where:
* `neptune send` -> run in the Google Cloud
* `experiment_manager.py` -> starting point of the experiment, neptune starts execution here
* `--worker gcp-gpu-medium` -> type of worker on the Google Cloud. Check [Compute Resources section](https://neptune.ml/pricing/) for more details.
* `--config neptune_config.yaml` -> configuration file, that inform neptune what to do
* `--environment pytorch-0.2.0-gpu-py3` -> initial environment with PyTorch with GPU support and standard data science packages. Remaining packages are defined in the requirements.txt file. Neptune installs them automatically.
* ` -- ` -> after this special sign you can specify scheme of your pipeline
* `train_evaluate_predict_pipeline` -> run everything
* `--pipeline_name unet` -> here you put the name of pipeline you want to run.

### run locally
Alternatively, you can run experiment locally (make sure that directories are defined correctly -- see below):

```bash
neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name unet
```
Where:
* `neptune run` -> ou run your experiment on your local infrastructure and observe experiment progress online.
* `experiment_manager.py` -> starting point of the experiment, neptune starts execution here
* ` -- ` -> after this special sign you can specify scheme of your pipeline
* `train_evaluate_predict_pipeline` -> run everything
* `--pipeline_name unet` -> here you put the name of pipeline you want to run.

## Experiment as code
We propose code-driven approach to experiments. By this, we mean that your experiment and its configuration is fully defined in the code that is version controlled. Thanks to this, you can associate each experiment with git commit. This gives you control over your experimentation work and enables you to re-run them easily. This feature may be very useful at the later stage of the competition.

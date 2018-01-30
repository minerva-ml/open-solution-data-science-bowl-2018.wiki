# Prerequisites
You set-up open solution correctly. Check [Installation page](https://github.com/neptune-ml/data-science-bowl-2018/wiki/Installation) for more info.

# Simple, initial configuration:
In the `neptune_config.yaml` (L30) you can see this:
```python
  # Local Environment
  data_dir: /path/to/dsb_data
  meta_dir: /path/to/metadata
  masks_overlayed_dir: /path/to/masks_overlayed
  experiment_dir: /path/to/experiment/working/dir
```

1. `data_dir` should contain data downloaded directly from Kaggle and unzipped.
2. `meta_dir` should contain an output, computed using [this]() pipeline.
3. `masks_overlayed_dir` should contain an output, computed using [this]() pipeline.
4. `experiment_dir` your working directory, where pipeline will save results.


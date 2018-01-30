# Prerequisites
You set-up open solution correctly. Check [Installation page](https://github.com/neptune-ml/data-science-bowl-2018/wiki/Installation) for more info.

# First configuration:
Open solution implements computational steps, that user defines.

In the `neptune_config.yaml` (L23) you can see this block of code:
```python
parameters:
  # Cloud Environment
  #data_dir:            /public/dsb_2018_data/
  #meta_dir:            /output/dsb/
  #masks_overlayed_dir: /output/dsb/masks_overlayed/
  #experiment_dir:      /output/dsb/experiments/

  # Local Environment
  data_dir: /mnt/ml-team/dsb_2018/data
  meta_dir: /mnt/ml-team/dsb_2018/files
  masks_overlayed_dir: /mnt/ml-team/dsb_2018/files/masks_overlayed
experiment_dir: /mnt/ml-team/dsb_2018/kamil/dsb```

1. `data_dir` should contain data downloaded directly from Kaggle and unzipped.
2. `meta_dir` should contain an output, computed using [this]() pipeline.
3. `masks_overlayed_dir` should contain an output, computed using [this]() pipeline.
4. `experiment_dir` your working directory, where pipeline will save results.


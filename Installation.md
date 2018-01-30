This page covers installation steps that is:
1. [git clone the code](#clone)
2. Create [Python virtualenv](#virtualenv)
3. [Install requirements](#requirements)
4. Register and login to [Neptune](#neptune)

### Prerequisites
1. Python 3.5
2. Ubuntu OS (open solution is developed and tested on Ubuntu 16.04 machines only)

### Get the code <a name="clone"></a>
Clone or download [DSB open solution](https://github.com/neptune-ml/data-science-bowl-2018) code. Type:
```bash
$ cd your/working/directory
$ git clone https://github.com/neptune-ml/data-science-bowl-2018
```
*Note that you must have writing permission in your working directory.*

### Setup [virtualenv](https://virtualenv.pypa.io/en/stable/) <a name="virtualenv"></a>
1. Create virtualenv:
```bash
$ cd your/working/directory
$ virtualenv dsb_open_solution -p python3.5
```
Note that you must have writing permission in your working directory.

2. Activate newly created environment:
```bash
$ source dsb_open_solution/bin/activate
```

### Install [PyTorch](http://pytorch.org) <a name="requirements"></a>
DSB open solution uses [PyTorch](http://pytorch.org), which comes with GPU acceleration or without it. Note that it is **highly recommended to train your solution on GPU**. You can install PyTorch, by following [PyTorch Get Started](http://pytorch.org/). Make sure that you picked python 3.5 and appropriate CUDA version (or no CUDA if you want to work on CPUs).

### Install open solution requirements
While your environment is activated (check [Setup virtualenv](#virtualenv) section), install remaining requirements:
```bash
$ cd path/to/open_solution/code
$ pip3 install -r requirements.txt
```

### Register in Neptune (optional) <a name="neptune"></a>
[Neptune](https://neptune.ml 'Machine Learning Lab') is our experiments monitoring system. It allows you to easily track the progress of your experiments and check intermediate results (check `Image channel` inside 😃).

1. Go to https://neptune.ml/ and create your account.
2. Go to Neptune Dashboard and create a project called `data_science_bowl` with key DSB.
3. Log in to Neptune:
```bash
$ neptune login
```

At this point you are all set 😃. Go to [Experimentation guideline](https://github.com/neptune-ml/data-science-bowl-2018/wiki/Experimentation-guideline) to run your first experiment!

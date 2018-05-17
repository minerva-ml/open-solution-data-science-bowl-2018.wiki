This page covers installation steps for the open solution:

1. [Get the code](#clone)
2. [Create a Python virtualenv](#virtualenv)
3. [Install Pytorch](#pytorch)
4. [Install the rest of the open solution requirements](#requirements)
3. [Register on Neptune (optional)](#neptune)

<a name="prerequisites"></a>
#### Prerequisites
- Python 3.5

__Note__: This open solution is developed and tested on Ubuntu 16.04 machines only.
If you run into unexpected issues while running the solution on another OS - consider adding a GitHub issue on our repo.
#
### 1. Get the code <a name="clone"></a>
Clone or download [DSB open solution](https://github.com/minerva-ml/open-solution-data-science-bowl-2018) code. Type:
```bash
$ cd your/working/directory
$ git clone https://github.com/minerva-ml/open-solution-data-science-bowl-2018
```
*Note that you must have writing permission in your working directory.*

### 2. Create a Python [virtualenv](https://virtualenv.pypa.io/en/stable/) <a name="virtualenv"></a>
2.1.  Install virtualenv

 [Virtualenv](https://virtualenv.pypa.io/en/stable/) is a tool we recommend for creating isolated Python environments. It can be installed as follows:
 ```bash
 $ [sudo] pip3 install virtualenv
```

2.2 Create a virtualenv for the DSB 2018 open solution:
```bash
$ cd your/working/directory
$ virtualenv dsb_open_solution -p python3.5
```
(Note that you must have writing permission in your working directory.)

2.3. Activate the newly created environment:
```bash
$ source dsb_open_solution/bin/activate
```

### 3. Install [PyTorch](http://pytorch.org) <a name="pytorch"></a>
The DSB open solution uses [PyTorch](http://pytorch.org), which comes in two flavours: with and without GPU support. 
Due to computational burden of deep learning models used in this solution, it is **highly recommended to train your solution on a GPU**. 

If you don't have a GPU on your local machine, you can use cloud GPU instances (e.g. through [Neptune](#neptune), using your free $5 credit).

Find the correct way of installing PyTorch on your system by following [PyTorch Get Started](http://pytorch.org/). Make sure that you picked Python 3.5 and the appropriate CUDA version (or no CUDA if you don't have a local GPU).

### 4. Install the rest of open solution requirements <a name="requirements"></a>
Once your environment is activated (see [Setup virtualenv](#virtualenv) section), install the remaining requirements:
```bash
$ pip3 install -r requirements.txt
```
### 5. Register on Neptune (optional) <a name="neptune"></a>
[Neptune](https://neptune.ml 'Machine Learning Lab') is our experiments monitoring system. 
It makes it easy to track the progress of your experiments, check intermediate results, and reproduce results of every experiment you run.

To register on Neptune, follow these steps:

5.1. Go to https://neptune.ml/ and create your account.

5.2. Go to Neptune Dashboard and create a project called `data_science_bowl` with key DSB.

5.3. Log in to your Neptune account:
```bash
$ neptune account login
```

You get free $5 credit for your experiments.
#

At this point you are all set. Go to [experimentation guideline](https://github.com/minerva-ml/open-solution-data-science-bowl-2018/wiki/Experimentation-guideline) to learn how to run your first experiment!

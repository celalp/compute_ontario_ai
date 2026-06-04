# Compute Ontario Summer School Extracting Information from Health Data using AI notes

This repo contains the presentation and the hands on demo for the Compute Ontario Summer School Extracting Information from Health Data using AI lecture. 

The code that will be demonstrated in the lecture is in the jupyter notebook with some notes. There might be slight changes to the code during the hands on presentation but the 
topics covered will mostly be the same. 

If you want to follow along you will need:

1. At least 10GB of space (we will download some models)
2. A CUDA 12.x (at least) compatible GPU with > 8GB of vram

To install the dependencies first install conda [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html). After installation you will need to create 
the environment and download all the dependencies. There are quite a few of them and some of them (cuda runtime stuff) are quite large and this may take some time. 

Additionally the demo is prepared for a system that run cuda 13.0. If your system does not support it you will need to change the cuda version in the code. You can check which cuda version
you are using by running `nvidia-smi` in the terminal. 

After installing cuda you can clone this repository:

```bash
git clone https://github.com/celalp/compute_ontario_ai
```

This will download all the files in this repository under the compute_ontario_ai folder. You can then create the conda environment:

```bash
cd compute_ontario_ai
conda env create -f environment.yaml
```

After the environment is successfully created you can activate it using `conda activate compute_ont_ai`. This environment comes with jupyter lab installed you can run `jupyter lab` in your system and 
start using after the browser launches the jupyter lab. 
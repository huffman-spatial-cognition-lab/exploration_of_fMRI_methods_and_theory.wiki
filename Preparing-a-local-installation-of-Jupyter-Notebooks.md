# Setting up a local installation of Jupyter Notebooks
Another option is to install Jupyter Notebooks locally on a computer (e.g., on a physical computer in a computer lab). Here, I would highly recommend using Anaconda. 

## Step 1: Download Anaconda
You can download Anaconda here: https://www.anaconda.com/download

## Step 2: Create a new environment
I recommend that you create a new environment, so that any packages we download, etc. will not change your base environment. This will also be desirable because you can specify certain versions of Python and nilearn, though that should not be necessary for the purpose of these notebooks. To create a new environment, you will use the Anaconda Powerpromt (Windows) or Terminal (Mac, Linux) and type the following:

```bash
conda create --name neuro --clone base
```

## Step 3: Activate the new environment
Then, you will need to activate that environment (note: you need to do this every time that you open Anaconda Viewer, Anaconda Powerpromt, or Terminal):

```bash
conda activate neuro
```

## Step 4: Install Nilearn
Then, you can install Nilearn:

```bash
pip install -U nilearn
```

Now, [please click here to move on to Step 3](https://github.com/huffman-spatial-cognition-lab/exploration_of_fMRI_methods_and_theory/wiki#step-3-run-the-notebooks) for instructions on how to run the notebooks.
# Documentation for the exploration_of_fMRI_methods_and_theory
Welcome to the exploration_of_fMRI_methods_and_theory wiki! Here, I will describe how to get things up and running for the Python notebooks.

## Step 1: Get the code onto your computer! 
The first order of business is to get the code from this repository onto your computer (or JupyterHub, etc.), and there are two basic methods here:

### Method 1: "Download" the files
The simplest method for getting the notebooks is to simply download the code. Simply go to the main page of the repository https://github.com/huffman-spatial-cognition-lab/exploration_of_fMRI_methods_and_theory and click the green "Code" button and click on "Download ZIP". Then, you can unzip this file on your computer (for Windows and Linux, but this should automatically unzip on Mac).

Please move on to Step 2 (below) for instructions on how to get your machine ready to run the notebooks.

### Method 2: "Clone" the repository
When we talk about GitHub, we use the word "clone" to mean we can essentially download or copy that information from the project (called a "repository"). You will need to have 1) a GitHub account and 2) git installed on your computer, then you can use the typical call from the Terminal (Mac, Linux) or GitBash (Windows):

```bash
git clone git@github.com:huffman-spatial-cognition-lab/exploration_of_fMRI_methods_and_theory.git
```

Please move on to Step 2 (below) for instructions on how to get your machine ready to run the notebooks.

# Step 2: Get your machine ready for running the notebooks!
## Method 1: JupyterHub (via your institution)
In my classes, I use JupyterHub, which was set up by IT at Colby College. This method is very easy for me because it allows all students in my class to access Python via a web browser and we can all have access to data drives at the College. IT installed the relevant packages (nilearn), and everything runs smoothly. Thus, you would simply need to have your IT department (or yourself if you have the proper permissions) install nilearn:

```bash
pip install -U nilearn
```

Please move on to Step 3 (below) for instructions on how to run the notebooks.

### Method 2: Local installation (Jupyter Notebooks via Anaconda)
Another option is to install Jupyter Notebooks locally on a computer (e.g., on a physical computer in a computer lab). Here, I would highly recommend using Anaconda. You can download Anaconda here: https://www.anaconda.com/download

Then, I recommend that you create a new environment, so that any packages we download, etc. will not change your base environment. This will also be desirable because you can specify certain versions of Python and nilearn, though that should not be necessary for the purpose of these notebooks. To create a new environment, you will use the Anaconda Powerpromt (Windows) or Terminal (Mac, Linux) and type the following:

```bash
conda create --name neuro --clone base
```

Then, you will need to activate that environment (note: you need to do this every time that you open Anaconda Viewer, Anaconda Powerpromt, or Terminal):

```bash
conda activate neuro
```

Then, you can install nilearn:

```bash
pip install -U nilearn
```

Please move on to Step 3 (below) for instructions on how to run the notebooks.

### Method 3: Google Colaboratory (no installation required)
Google Colaboratory offers a straightforward method for running Python notebooks, with absolutely no installation of any software required. The only requirement is that students would have to have a Google account (e.g., via Gmail); however, you might even be able to think up workarounds for this requirement (e.g., if you set up a Google account that your students could share for your classes, but this might be difficult because everybody would have access to all of the files). Thus, literally all that you have to do is give students access to the Colaboratory file and they can work with it. 

Please move on to Step 3 (below) for instructions on how to run the notebooks.

## Step 3: Run the notebooks!
Here, there are three methods for running the notebooks, which directly correspond to the method you chose in Step 2:

### Method 1: JupyterHub (via your institution)
If you run the notebooks via JupyterHub (Step 2, Method 1), then you will launch JupyterHub (likely by navigating to the proper page in your web browser), then you will upload the file by clicking on "Upload" and then navigate to the location in which you saved the notebook and select your desired file. Then, be sure to click on the blue "Upload" button and the file should open automatically. You are now ready to run the notebook!

### Method 2: Local installation (Jupyter Notebooks via Anaconda)
If you run the notebooks via a local installation of Jupyter Notebooks (Step 2, Method 2), then you will need to upload the notebooks by doing the following:

#### Step 1: Open AnacondaPrompt (Windows) or Terminal (Mac)
Then, we need to activate our environment with Nilearn
```bash
conda activate neuro
```

#### Step 2: Launch Jupyter Notebooks
```bash
jupyter notebook
```

#### Step 3: Upload the Python notebook
Then, the Jupyter Notebook will open in a web browser. Now, you can upload the notebook by clicking on "Upload" and then navigate to the location in which you saved the notebook and select your desired file. Then, be sure to click on the blue "Upload" button and the file should open automatically. You are now ready to run the notebook!

### Method 3: Google Colaboratory
If you run the notebooks via Google Colaboratory (Step 2, Method 3), then you can simply upload one of the Google Colaboratory files and you are ready to run it. Specifically, here are the two steps:

#### Step 1: Open Google Colaboratory
Navigate to the following link: https://colab.research.google.com

#### Step 2: Upload the file from your computer to Google Colaboratory
Click "File" and then "Upload notebook". Now, please be sure that you upload one of the files from the google_colaboratory folder. You are now ready to run the notebook!

## Please contact me with questions or feedback!
You are hopefully up and running with the notebooks! If you have any trouble with any of these steps, then please let me know. I am eager to make these resources as helpful as possible, so please reach out to me (Derek J. Huffman) with any questions, suggestions, or feedback of any kind.
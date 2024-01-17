# Information about how to run the Python notebooks locally via Jupyter Notebooks.
If you run the notebooks via a local installation of Jupyter Notebooks (Step 2, Method 2), then you will need to upload the notebooks by doing the following for either the command line (Method 1, my preferred option) or via Anaconda Navigator (Method 2, point and click on the GUI):

## Method 1: Command line
### Step 1: Open AnacondaPrompt (Windows) or Terminal (Mac)
Then, we need to activate our environment with Nilearn
```bash
conda activate neuro
```

### Step 2: Launch Jupyter Notebooks
```bash
jupyter notebook
```

Then, [click here to move on to Step 3](https://github.com/huffman-spatial-cognition-lab/exploration_of_fMRI_methods_and_theory/wiki/Run-notebooks-locally-via-Jupyter-Notebooks/#step-3-upload-the-python-notebook) below.

## Method 2: Anaconda Navigator (point and click via the GUI)
### Step 1: Open Anaconda Navigator and activate our environment
Double click the Anaconda Navigator. Then activate our environment by clicking where it says on "base (root)" and selecting "neuro" (here, this will be next to the "All applications" and "on" icon and text at the top of the window.

### Step 2: Launch Jupyter Notebooks
Click on the icon for Jupyter Notebooks.

## Both methods:
### Step 3: Upload the events.csv file and the Python notebook
Then, you will upload the events.csv file from the repository by by clicking on "Upload" and then navigate to the location in which you saved the repository and open the events.csv file. Then, be sure to click on the blue "Upload" button and the file should open automatically. Note that if you have access to shared drives, then you can upload this file and install the Haxby data on the shared drive so that students only need to upload the notebook. You can change the notebooks to access your location of the data via the ```datapath``` variable in the notebooks.

After you have uploaded the events.csv file, then you can upload the desired notebook by clicking on "Upload" and then navigate to the location in which you saved the repository and and select your desired file. Then, be sure to click on the blue "Upload" button and the file should open automatically. 

You are now ready to run the notebook!

Note that I also have video walkthroughs for these analysis notebooks, which you can find [here for Exploration: Activation Analysis](https://github.com/huffman-spatial-cognition-lab/exploration_of_fMRI_methods_and_theory/wiki/Video-walkthrough:-Activation-analysis) and [here for Exploration: Multivariate pattern analysis (MVPA)](https://github.com/huffman-spatial-cognition-lab/exploration_of_fMRI_methods_and_theory/wiki/Video-walkthrough:-MVPA).
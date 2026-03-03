# Homework 3: Supervised Machine Learning
UIC CS 418, Spring 2026

(Updated 02/25/2026)

## Files/Folders
* `README.md` (this file): Information about environment setup and how to get started with this homework.
* `hw3.ipynb`: Jupyter notebook for this homework assignment.
* `hw3.py`: Python script with empty function definitions as a template for submission to Gradescope.
* `tweets_train.csv`: Tweets training data.
* `tweets_test.csv`: Tweets testing data.

## Setup and Prerequisites

If you submitted or worked on homework 1/2, then you probably know what to do for setting up this homework. If not, you may read how to setup a Python environment for this and other homeworks below under the heading **First Time Setup**.

## First Time Setup

### Google Colab

We will first setup Google Colab: https://colab.research.google.com/

If you have never used Google Colab before, visit https://colab.research.google.com, create a new notebook (File -> New notebook), and save the notebook.

Open Google Drive (https://drive.google.com/). You should have a directory named *Colab Notebooks*. Upload the entire folder (New -> Folder Upload), *HW3* into that *Colab Notebooks* folder.

Select hw3.ipynb, and follow the instructions in the notebook.

### Local Setup: Anaconda/Miniconda

The easiest way to start working with jupyter notebooks locally is via the [Anaconda](https://www.anaconda.com/) distribution. Anaconda is a package and environment manager for python that is bundled with the most popular data science packages in python. Download the installer (if you haven't already): https://www.anaconda.com/download/success. You may choose either Anaconda or Miniconda, depending on availability of space. You may find the instructions on how to use the installer for your specific OS here: https://docs.anaconda.com/anaconda/install. We highly recommend carefully going through the instructions above to avoid running into issues with conda after installation.

We will now show how to create an environment with Python version 3.13 ([What is an environment?](https://docs.anaconda.com/working-with-conda/environments/)). For this and all following assignments, please make sure that you are on an environment with Python version 3.10 or higher to avoid issues with the autograder.

If you already have anaconda, make sure it’s updated to the latest version:

`bziebart@bziebart-ThinkPad-X390:~$ conda update conda`

If the `conda` command cannot be found (and you have included conda in the system PATH during installation), then make sure you have closed and re-opened the terminal window after installing it. On Windows, if you haven't selected the "Add Anaconda3 to my PATH variable" (which is recommmended), then open the Anaconda Prompt (instead of CMD or Powershell) to use the `conda` command and to access your Python environments within Anaconda. Alternatively, if you use WSL (Windows Subsystem for Linux), you can install Miniconda/Anaconda on a linux distro within WSL and use it via VS Code remotely (See https://code.visualstudio.com/docs/remote/wsl-tutorial). 

#### Environment Creation

Here we create a Python 3.13 environment with packages `numpy`, `pandas`, and `ipykernel` preinstalled:

`bziebart@bziebart-ThinkPad-X390:~$ conda create -n cs418env python=3.13 numpy pandas ipykernel`

Now activate the environment:

`bziebart@bziebart-ThinkPad-X390:~$ conda activate cs418env`

#### Homework Setup (Applies to all Homeworks)

Make sure you are in a terminal with the environment `cs418env` already activated.

Now create a directory for the homework (e.g., HWX)

Move HWX.zip to that directory and unzip it. Alternatively, depending on how you unzip HWX.zip, it might create a folder of the same name for your. We use "X" in place of homework number.

Change to the homework directory in the terminal:

`(cs418env) bziebart@bziebart-ThinkPad-X390:$ cd path/to/HWX`

(The path should use backslash('\\') as separator if on Windows. Otherwise usage of `cd` command is identical to that on Mac OS or Linux)

This should change the current directory to your newly created `HWX` directory.

Now start the Jupyter notebook:

`(cs418env) bziebart@bziebart-ThinkPad-X390:~/HWX$ jupyter notebook &`

(If you are on Miniconda and this command does not work, you might need to install `jupyter` using `conda install jupyter`)

This should open a Jupyter webpage in your web browser displaying contents of the current directory (HWX).

The Python notebook files in this directory will all have the extension `.ipynb`. You can click on those to open them in another tab and start working.

Use of the Jupyter program is not mandatory and you may use either PyCharm or VS Code if you are comfortable with those.

## Homework 3 Required Packages

For this homework we need Python packages that enable us to work with natural language data, perform machine learning, and help with data visualization. In particular we need the following packages:

1. `sklearn` (or scikit-learn)
2. `nltk`
3. `matplotlib`
4. `seaborn`
5. `numpy`
6. `pandas`

The Google Colab environment comes pre-loaded with these packages. If you are working locally, you may also have some (or all) of these packages in your environment. 

Executing the code cell containing the import statements for each of these packages should let you know if you need to install any of them -- by way of an `ImportError`. Anaconda/Miniconda users can use either command `pip install <package-name>` or `conda install <package-name>` in a terminal -- **after activating the environment `cs418env`**.

If any of these packages are missing for you on Google Colab (very unlikely), you can install them by creating a new code cell at the very top of your notebook and writing in it the installation command `pip install <package-name>` preceded with the `!` operator, followed by executing it. 

NOTE: for package `sklearn` the pip/conda installation candidate is named `scikit-learn`. To import it, we still write `import sklearn`. 

## Homework 3 How-To

## hw3.ipynb

Open `hw3.ipynb` and follow the instructions in the notebook.

You need to complete all code and answer all questions denoted by **Q#** in this notebook. When you are done, you should convert your **hw3.ipynb** to PDF format **using [this](https://colab.research.google.com/drive/1tdn4S8lloYdboh6YKlWaQ6XPEgsr0CT8?usp=sharing) Google Colab notebook**, and upload the PDF file to *Homework 3 - notebook pdf* on Gradescope, **tagging each question**. This notebook might take a while to execute, so plan your submission accordingly.

This homework is partially autograded. You need to copy all functions that are part of questions Q1-Q9 to `hw3.py`. That includes `process()`, `process_all()`, `create_features()`, `create_labels()`, `class MajorityLabelClassifier()`, `learn_classifier()`, `evaluate_classifier()`, `best_model_selection()` and `classify_tweets()`. You need to upload a completed Jupyter notebook (`hw3.ipynb` file) and `hw3.py` to *Homework 3 - code* on Gradescope. We have provided a template file (`hw3.py`) containing imports, some hints, and function skeletons.

For undergraduate students who work in a team of two, only one student needs to submit the homework and tag the other student on Gradescope.

# DanceONteach Development Environment Setup

The development environment used for **danceONteach** is [Quarto](https://quarto.org/docs/get-started/). This wiki page outlines the instructions and tools you will need to setup your Quarto development environment. Knowledge of working with command-line terminals is assumed.



## 1. Installing Quarto

Install Quarto by following the [installation instructions](https://quarto.org/docs/get-started/) on the Quarto website.

After installing Quarto, proceed to the next step of the installation instructions (_Step 2: Choose your tool and get started_) and select _Jupyter_. This will redirect you to the [instructions/tutorial for installing and working with Jupyter](https://quarto.org/docs/get-started/hello/jupyter.html) for Quarto. You can read through the tutorial page, but that is not necessary at this point — read up until the [Rendering](https://quarto.org/docs/get-started/hello/jupyter.html#rendering) section, which will instruct you to download a Jupyter notebook file (`hello.ipynb`). 

Download the notebook file into a directory (e.g., `danceONteach-dev`) that you plan to use for danceONteach development. You will use that as a test file for the rest of the instructions in this wiki page.


## 2. Setting up Python environments and Jupyter

The main development environment danceONteach uses for Quarto is Jupyter. For danceONteach development, you will create a custom Python environment that will house all the necessary packages you will need for development. Having your custom Python environment dedicated for danceONteach development will enable you to keep development-specific packages within a "sandbox" without it affecting the rest of the Python installations/versions in your machine. 

There is a [Quarto tutorial](https://quarto.org/docs/get-started/hello/jupyter.html) to install and set up Jupyter as your Quarto development environment, but distributions can be iffy depending on your machine (particularly on Mac), so the instructions in this wiki will use Conda (through Anaconda) for custom environment management.


### 2.1. Installing Anaconda

Install [Anaconda](https://www.anaconda.com/products/distribution/installation-success), which includes Conda. You will use Conda to manage Python environments in your machine. 

After installing, a good resource to look through would be the [Anaconda Documentation User Guide](https://docs.anaconda.com/anaconda/user-guide/?utm_source=anaconda.com&utm_medium=individual-get-started), which has links about the different resources within the Anaconda distribution. 


### 2.2. Using Conda to create and manage environments

The key tool that you will be using for Python environment management is [Conda](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html). 

Using a command line terminal, navigate to the directory where you downloaded the Jupyter notebook test file from [Step 1](#1-installing-quarto). Create a Python development environment specifically for danceONteach by entering the following command: `conda create --name danceonteach python=3.10`. This should create a new Python environment that has version 3.10 of Python included.

Check the Python environments that are available to you with the following command: `conda info --envs`. The `danceonteach` environment should appear in the list.

Activate the environment that you created by entering the following command: `conda activate danceonteach`


### 2.3. Install packages within the Python environment

You will need three packages to get started with danceONteach development with Quarto: _Jupyter_, _Matplotlib_, and _Plotly_. 
Using the command line terminal (assuming you have activated the `danceonteach` environment), install each of these packages by entering the following commands:
1. Jupyter: `conda install jupyter`
2. Matplotlib: `conda install matplotlib`
3. Plotly: `conda install plotly`

Installing these packages may require other packages to be installed. Simply type in `y` (yes) when prompted within the terminal.

After installing the packages, you can check that they are installed within your `danceonteach` environment through the following command: `conda list`


## 3. Running Jupyter and rendering Quarto within your Python environment

Using the terminal (still within the `danceonteach` environment), enter the following command to run Jupyter and open the `hello.ipynb` test notebook file: `python3 -m jupyter lab hello.ipynb` 

This will open up a browser tab/window, run Jupyter Lab, and open the test notebook file within the Jupyter Lab instance — this instance will typically run from `localhost:8888`, but this can vary depending on your machine and available ports. Opening the Jupyter Lab instance in your browser indicates a successful installation and setup of your Quarto development environment!

Rendering the raw `hello.ipynb` test notebook file into an HTML page can be done within Jupyter Lab in your browser. Follow the instructions in the [Quarto Jupyter tutorial page](https://quarto.org/docs/get-started/hello/jupyter.html#rendering) (read from the _Rendering_ section) for authoring, previewing, and rendering Quarto pages. 

**IMPORTANT NOTE:** The instructions from the [Quarto Jupyter tutorial page](https://quarto.org/docs/get-started/hello/jupyter.html#rendering) will require you to create a new Terminal within Jupyer Lab to use for Quarto commands. When you do so, make sure to activate the Python environment you created (e.g., `danceonteach`) before entering your Quarto commands: e.g., `conda activate danceonteach`


## Summary and Important Commands

1. Create a new Python development environment named `danceonteach` in Conda with Python version 3.10 included: `conda create --name danceonteach python=3.10`

2. List the Python environments that are available to you: `conda info --envs`

3. Activate the environment that you created: `conda activate danceonteach`

4. Install packages in your Conda environment:

    a. Jupyter: `conda install jupyter`

    b. Matplotlib: `conda install matplotlib`

    c. Plotly: `conda install plotly`

5. List the installed packages in your Conda environment: `conda list`

6. Run Jupyter and open the `hello.ipynb` test notebook file: `python3 -m jupyter lab hello.ipynb` 

7. Press `ctrl` + `C` to shut down a Jupyter Notebook session in the terminal.

8. Render a Quarto notebook to a specific format (see [Rendering](https://quarto.org/docs/get-started/hello/jupyter.html#rendering) in the Quarto documentation for more formats): `quarto render hello.ipynb --to html`
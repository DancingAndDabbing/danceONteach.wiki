Install Quarto by following the [installation instructions](https://quarto.org/docs/get-started/) on their website.

The main danceONteach development environment for Quarto is Jupyter. There is a tutorial [here](https://quarto.org/docs/get-started/hello/jupyter.html) to install and set up Jupyter as your Quarto development environment, but distributions can be iffy depending on your machine (particularly on Mac), so the instructions here will use Anaconda for environment management.

Install [Anaconda](https://www.anaconda.com/products/distribution/installation-success), which you will use to manage Python environments in your machine. After installing, a good resource to look through would be the [Anaconda Documentation User Guide](https://docs.anaconda.com/anaconda/user-guide/?utm_source=anaconda.com&utm_medium=individual-get-started), which has links to the different resources within the Anaconda Navigator. 

The key tool that you will be using for Python environment management is [Conda](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html). 

Create a Python development environment specifically for danceONteach by entering the following command: `conda create --name danceon`

Activate the environment that you created by entering the following command: `conda activate danceon`

(_You can check what environments are available to you with the following command:_ `conda info --envs`)
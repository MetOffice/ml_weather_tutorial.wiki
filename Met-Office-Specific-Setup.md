
In this tutorial we will be using Jupyter Hub on Spice. 
We will be using conda environments for running the data science and machine learning libraries required for this tutorial. 
It would be best if everyone can try setting up their environment before the start of the tutorial to help things to run smoothly.  

Summary of steps for running on Met Office IT:
* set up access to jupyterhub on spice (this is recommended over VDI for this tutorial).
* clone the repository
* check conda (on linux) work
* set up access to conda environments (either create on link to existing)
  * pre-existing environments
    * scikit-learn - `/project/informatics_lab/data_science_cop/ml_tutorial/conda/ml_weather_tutorial_sklearn/`
    * tensorflow - `/project/informatics_lab/data_science_cop/ml_tutorial/conda/ml_weather_tutorial_tensorflow/`
* check you have access to data on `/project/informatics_lab/data_science_cop/ml_tutorial/`
* try running the first notebook.
  * **PLEASE NOTE - You do not need to download the data on Met Office systems.** The instructions in the general setup do not apply, as the data is stored in a central location on Met Office IT `/project/informatics_lab/data_science_cop/ml_tutorial`. This is the default location where the notebooks look for the data, so no data set up is required for MO IT systems.

## Setup Steps  

Follow these steps to prepare your compute environment to run the tutorial notebooks.

### 1. Clone this repository 
This should be done in a Linux terminal. 
If you have a VDI, log into your VDI and launch a terminal.
You can also log in through remote desktop to `elsra1`, or you can open a terminal through JupyterHub on SPICE.

Navigate to the folder you wish to store this tutorial in, and clone the repository using:

```bash
git clone https://github.com/informatics-lab/ml_weather_tutorial/ 
```

### 2. Set up the `conda` environments for this tutorial

(These instructions are for Met Office IT. General instructions  can be found [here](Setup-Instructions))

If you have never used `conda` on linux before, please follow these instructions to set it up with the required Met Office security precautions:<br>
https://metoffice.sharepoint.com/sites/TechnologyCommsSite/SitePages/Tooling/Artifactory/Authenticating-Conda-with-Artifactory.aspx 

You can check whether `conda` is working correctly by running the following command, which should list all available `conda` environments on your system:
```bash
conda env list
```

For this tutorial, there are conda environments defined in the repository through requirements files. This can be found in the [environments](../../tree/main/environments) folder. There three options for installation
* Pre-existing environments - You can use these by creating symbolic links to those. 
* Conda "lock" file - Install a conda envirnment from a platform specific file
* Conda requirements file - Install conda environment from portable environment specification, which is more likely to work over time and different platforms, but can take a while.

#### Use pre-existing conda environments

Conda environment definiitions are stored in the `~/.conda/envs/` directory on linux. To use a pre-existing environment you need to create a symolic link in that folder to where the environment definiiton is stored. The environments for this tutorial can be found here:
* scikit-learn - `/project/informatics_lab/data_science_cop/ml_tutorial/conda/ml_weather_tutorial_sklearn/`
* tensorflow - `/project/informatics_lab/data_science_cop/ml_tutorial/conda/ml_weather_tutorial_tensorflow/`

You then need to create the symbolic links. If the .conda/envs directory does not exist, you may need to create it. The command for creating the symbolic links is:
```bash
cd ~/.conda/envs
ln -s /project/informatics_lab/data_science_cop/ml_tutorial/conda/ml_weather_tutorial_sklearn ml_weather_tutorial_sklearn 
ln -s /project/informatics_lab/data_science_cop/ml_tutorial/conda/ml_weather_tutorial_tensorflow ml_weather_tutorial_tensorflow
```

#### Building a conda envrironment from a "lock" file

You can then build the `conda` environments needed for these tutorials using the following commands (these can take a few minutes to complete):
```bash
cd ml_weather_tutorial
conda env create --file environments/req_sklearn_spice_lock.yml
conda env create --file environments/req_tensorflow_spice_lock.yml
```

#### Building a conda envrironment from scratch
You can specify a conda environment through a requirements file. See the [general setup instructions](Setup-Instructions) for more info about conda requirements files. These provide a definiiton of the key packages to be installed, but don't specify the exact build or all packages. Conda will workout all the dependencies that need to be installed. The advantage is that this is more robust over time, but the disadvantage is that the dependency can take a long time and a lot of memory. Use of spice for creating large conda environments is recommended, as a VDI can run out of memory.

```bash
cd ml_weather_tutorial
conda env create --file environments/requirements_sklearn.yml
conda env create --file environments/requirements_tensorflow.yml
```
### 3. JupyterHub on SPICE

For these tutorials we will be using JupyterHub on SPICE. This gives us access to more compute resources on SPUCE than using the VDI, and a convenient Jupyter interface to run the tutorial notebooks.

Start your own JupyterHub session on SPICE by going to https://jupyterhub.metoffice.gov.uk/. We recommend launching it in a web-browser on Windows for a smoother experience, but it will work on your VDI too.
Recommended resources
* *Number of processes* `4`
* *Memory* `16G`
* Time - this depends on how long you're using it for, in the tutorial I recommend `300`, which is 5 hours to cover the whole tutorial

You will need to log in with your **LINUX** username and password. This is the same the same used to log into other linux systems, such as VDI, if you have one. This is **not** your Windows username or email address.

You will then be presented with the usual SPICE option for requesting CPUs, memory and an amount of time. We recommend at least 2 cores, 8 GB of RAM and 300 minutes for this tutorial.

For more information on how to use JupyterHub on SPICE, please watch this 4 minute video:
https://web.microsoftstream.com/video/99527d1c-d4b2-47b7-9477-9adb70485a05  
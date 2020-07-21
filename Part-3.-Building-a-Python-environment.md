### With the NEMO and XIOS files obtained, it's time to create a Python environment!

### This step is important as the NEMO outputs are netCDF files. This means that the outputs we will obtain can be visualized using specific tools like **ncview** or **IDV**, or data analysis tools such as **R**, **MATLAB** or **Python**. 

### In this workshop, we will use **Python 3.7**.

***

## Python environment with Miniconda...
### What is Miniconda?
Miniconda is a smaller version of Anaconda, the popular data science toolkit. This smaller version contains conda and Python, the packages they depend on and other useful packages. Miniconda will also gives us access to the **conda install** command, to download additional libraries or packages from the Anaconda repository.

If you want to learn more about Miniconda, visit [this website](https://docs.conda.io/en/latest/miniconda.html). If you want to learn about Anaconda instead, go to its [official website](https://www.anaconda.com/).

### Creating a Python environment
Just like before, for this step you will be able to choose between 2 options. Whichever you choose, the result will be the same.

**Remember, you have to choose only one of the following options.**

***

* **Option A) Download pre-build executables.**
1. Open your Docker Desktop/Toolbox console.
2. Download a new Docker environment with Miniconda/Python on it (~3GB download necessary):

`docker pull continuumio/miniconda3`

`docker pull jelt/blz_python:firsttry`

3. Run the Docker environment you just downloaded:

`docker run -v $HOME/Belize_workshop:/Belize_workshop -t -i jelt/blz_python:firsttry /bin/bash`

4. Go to your Python diagnostics directory:

`cd /Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS`

5. **Now you can run diagnostic scripts! Go to the next section of this part to proceed with the tutorial.**

***

* **Option B) Build your own Python environment**
1. Open your Docker Desktop/Toolbox console.
2. Go to your Python tools folder inside the Belize workshop folder:

`cd $HOME/Belize_workshop/PYTHON_TOOLS`

3. Build a new Docker container for Python (do not forget to add the dot at the end):

`docker build -t blz_python .`

4. Run your new Docker container:

`docker run -v $HOME/Belize_workshop:/Belize_workshop -t -i blz_python /bin/bash`

5. Go to your Python diagnostics directory:

`cd /Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS`

6. **Now you can run diagnostic scripts! Go to the next section of this part to proceed with the tutorial.**

***

## Running diagnostic scripts.

**Let's check if our NEMO is working by running diagnostic scripts!**

To start with this section, you must have your Python container running and be inside the directory Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS.

The syntax for a diagnostic script is like this:

`python [script_name.py] [config_name]`

Following the example above, the `config` you use must have an associated file called `BLZ_config.py`. To make this easier to understand, see the next example:

`python NEMO_surface_var_diag.py BLZ`

We are using the **BLZ** config, therefore, we must have the `BLZ_config.py` file in our directory.

***

Once you run the diagnostic script, a prompt will appear.

This prompt will contain instructions on how to use it, but the commands you are interested in are:
* `a`, to add data.
* `pcolor`, to plot the data you added.

All the plots you make will be automatically saved inside the **FIGURES** folder in your **Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS** directory (the full directory should look like this: Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS/FIGURES).

***

## Congratulations! You have succesfully created a Python environment in a Docker container. Now you can continue to the fourth part of this tutorial!
### Let's check if our NEMO is working by running diagnostic scripts!

**To start with this section, you must have your Python container running and be inside the directory Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS.**

***

### Running diagnostic scripts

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

Use those commands in that order to plot your first figure (you only have to type an 'a', run it and the type 'pcolor' and run it again).

All the plots you make will be automatically saved inside the **FIGURES** folder in your **Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS** directory (the full directory should look like this: Belize_workshop/PYTHON_TOOLS/PYTHON_DIAGNOSTICS/FIGURES).

***

## Congratulations! You have succesfully visualized NEMO outputs. Now you can continue to the [sixth part of this tutorial](https://github.com/JSAcevedo2000/Belize_workshop_v2/wiki/Part-6.-Tracking-Lagrangian-particles-with-PARCELS)!
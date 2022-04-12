# Setting up NEMO

### Welcome to the setting up NEMO section! Here you will learn to modify the configuration of NEMO to obtain outputs of different length.

***

## Understanding how to configure NEMO.

If you have finished the tutorial on this repository, you have already succesfully ran NEMO! However, the output you obtained from NEMO was based in a predetermined configuration.

To start to configure our own NEMO, let's go to the EXP_demo folder, the path to get to this folder should look like this:

`C:\Users\(YourName)\Belize_workshop\RUN_NEMO\EXP_demo`

Once inside the EXP_demo folder, let's find the file called **namelist**. We will find two files with this name:

* namelist_cfg: (cfg = configuration), this is the file that NEMO used during the tutorial. We will be editing this file to change the output of NEMO.

* namelist_ref: (ref = reference), this is the default configuration of NEMO. You may want to keep it like this so if you accidentally mess up with the configuration file, you can always start again.

Both namelist files are required and used at all times, everything not defined in the namelist_cfg is taken from the namelist_ref

***

## Exploring the NEMO configuration.

Once inside the EXP_demo folder let's proceed to open the **namelist_cfg** file with our notepad or any text editor.

Inside the file, in the second section of it, we will find the "parameters of the run":

*    cn_exp      =  experience name
*    nn_it000    =  first time step
*    nn_itend    =  last  time step (std 5475)
*    nn_date0    =  date at nit_0000 (format yyyymmdd) used if ln_rstart=F or (ln_rstart=T and nn_rstctl=0 or 1)
*    nn_time0    =  initial time of day in hhmm
*    nn_leapy    =  Leap year calendar (1) or not (0)
*    ln_rstart   =  start from rest (F) or from a restart file (T)
*    nn_euler    =  start with forward time step if ln_rstart=T
*    nn_rstctl   =  restart control ==> activated only if ln_rstart=T
*    cn_ocerst_in   = suffix of ocean restart name (input)
*    cn_ocerst_indir = directory from which to read input ocean restarts
*    cn_ocerst_out   = suffix of ocean restart name (output)
*    cn_ocerst_outdir= directory in which to write output ocean restarts
*    ln_iscpl    = cavity evolution forcing or coupling to ice sheet model
*    nn_istate   = output the initial state (1) or not (0)
*    ln_rst_list = output restarts at list of times using nn_stocklist (T) or at set frequency with nn_stock (F)
*    nn_stock    =  frequency of creation of a restart file (modulo referenced to 1)
*    nn_stocklist = List of timesteps when a restart file is to be written
*    nn_write    =  frequency of write in the output file   (modulo referenced to nn_it000)
*    ln_mskland  =  mask land points in NetCDF outputs (costly: + ~15%)
*    ln_cfmeta   =  output additional data to netCDF files required for compliance with the CF metadata standard
*    ln_clobber  =  clobber (overwrite) an existing file
*    nn_chunksz  =  chunksize (bytes) for NetCDF file (works only with iom_nf90 routines)

As you can see, there are a lot of options to change. Some may have a small impact in our output, some will change it drastically and some may even "break" our output. For this section, we will only review a couple of this options.

***

## Changing our NEMO configuration.

For this example, we will change our model run length.

The NEMO output we obtained during the tutorial contained 10 days. Now, let's find out why there are 10 days and how we can change that value to other quantity of days.

The timestep (__rn_rdt__ or __Delta t__) of this ocean model is 60 seconds, this is based in the [Courant–Friedrichs–Lewy condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition) (CFL), which is a necessary condition for convergence while solving certain partial differential equations numerically. 

To modify the configuration to run for a longer period, we have to take the timestep in consideration because this is the basic time unit of our model. We define the length of our model run in timesteps by defining the:
* First time step
* Last time step

Subtracting the first time step from the last time step we obtain the total number of timesteps the model will run for.
To determine how long that is in time units we multiply by our timestep (Delta t) which is 60 seconds.
This is the total time in seconds we will be modelling. If we divide this by the number of seconds in a day (86,400s), this operation will result in the quantity of days that will appear in our output.
For the configuration used in the tutorial, we had:

  (first time step (1) - last time step (14,400)) * Delta t (60s) / seconds in a day (86,400) = total days of output (9.999 = 10)

or

  (14399 * 60) / 86400 = 9.9993 = 10 days.

Exploring the example above, we can notice that the number of timesteps we run the model for do not have a real meaning on their own, until it is combined with the Delta t.
If we want to change the number of days produced in our output we can back calculate the number of time steps we need to run for, and this is what we can easily change in the configuration. 

For example if we want to run for 5 days = 432000 seconds / (delta t= 60 seconds) = 7200 time steps.

Since our first time step is 1, we set our last time step to 7201.   


 It is possible to modify the Delta t, it should be optimized to minimized run time, however, this task is harder than just changing the number since we need to take in consideration the [CFL condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition):

  *The value for Delta t cannot be arbitrarely chosen, but must be obtained from a result of a mathematical procedure including the values of the speed of the current and the size of the grid used for the model.*

  To achieve the CFL condition we must take in consideration these factors:
  * u = magnitude of the velocity
  * dx = length interval

In this case:
  * *u* is the maximum speed of ocean currents (ex. 2m/s)
  * *dx* is the size of the grid we are using (ex. 1km)

  We can use the CFL formulation to find our ideal Delta t value once we have the values for *u* and *dx*.  

***

## Congratulations! Now you can setup your own NEMO configurations.

### Still want to learn more about this? Visit our ["what to do now?"](https://github.com/NOC-MSM/Belize_workshop/wiki/Where-to-continue-now) section to find about more content related to this workshop.

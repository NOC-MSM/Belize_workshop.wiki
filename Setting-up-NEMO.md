### Welcome to the setting up NEMO section! Here you will learn to modify the configuration of NEMO to obtain different outputs.

***

## Understanding how to configure NEMO.

If you have finished the tutorial on this repository, you have already succesfully ran NEMO! However, the output you obtained from NEMO was based in a predetermined configuration.

To start to configure our own NEMO, let's go to the EXP_demo folder, the path to get to this folder should look like this:

`C:\Users\(YourName)\Belize_workshop\RUN_NEMO\EXP_demo`

Once already the EXP_demo folder, let's find the file called **namelist**. We will find two files with this name:

* namelist_cfg: (cfg = configuration), this is the file that NEMO used on during the tutorial. We will be editing this file to change the output of NEMO.

* namelist_ref: (ref = reference), this is the default configuration of NEMO. You may want to keep it like this so if you accidentally mess up with the configuration file, you can always start again.

***

## Exploring the NEMO configuration.

Already inside the EXP_demo folder let's proceed to open the **namelist_cfg** file with our notepad or any text editor.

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

For this example, we will change our model time steps. 

In the NEMO output we obtained during the tutorial, there are 10 days contained. Now, let's find out why there are 10 days and how we can change that value to other quantity of days.

The timestep of this ocean model is based in the [Courant–Friedrichs–Lewy condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition) (CFL), which is a necessary condition for convergence while solving certain partial differential equations numerically. To modify the configuration while keeping this condition, we have to take in consideration:
* First time step
* Last time step
* Delta t (time step for the dynamics)
* Size of the grid
* Speed of the currents

This conditions interact in the following way:

  The first time step is sustracted from the last time step to obtain the total time step (in seconds). The total time step is multiplied by the Delta t 
  (which must also be in seconds) and divided by the number of seconds in a day (86,400s), this operation will result in the quantity of days that will 
  appear in our output. For the configuration used in the tutorial, we had:

  (first time step (1s) - last time step (14,400s)) * Delta t (60s) / seconds in a day (86,400) = total days of output (9.999 = 10)

  or
  
  (14399 * 60) / 86400 = 9.9993 = 10 days.

  Exploring the example above, we can notice that the timesteps do not have a real meaning on their own, until they are combined with the Delta t. If we 
  want to change the number of days produced in our output, we must modify our Delta t, however, this task is harder than just changing the number, we 
  need to take in consideration the [CFL condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition): 

  *The value for Delta t cannot be arbitrarely chosen, but must be obtained from a result of a mathematical procedure including the values of the 
  speed of the current and the size of the grid used for the model.*

  In this case, to achieve the CFL condition we must take in consideration these factors:
  * u = magnitude of the velocity
  * dx = length interval
  * dt = time step

  To change any of those factors, we must change the others accordingly as well to ensure our model is valid. For this example, to change the Delta t we 
  have to change *u* and *dx* too:
  * *u* is the maximum speed of ocean currents (ex. 2m/s)
  * *dx* is the size of the grid we are using (ex. 1km)

  We can use the CFL form to find our ideal Delta t value once we have the values for *u* and *dx*.  

***

## Congratulations! Now you can setup your own NEMO configurations.

### Still want to learn more about this? Visit our ["what do to now?"](https://github.com/jsaulo/Belize_workshop_v2/wiki/Where-to-continue-now%3F) section to find about more content related to this workshop.


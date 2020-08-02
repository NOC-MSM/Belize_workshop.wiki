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


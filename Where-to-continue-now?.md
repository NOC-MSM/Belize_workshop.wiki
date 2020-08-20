### If you have already completed this workshop and want to continue learning about NEMO, PARCELS or just ocean modelling in general, in this section we will give you some options to do so!

***

## Setup NEMO!

In this workshop we worked with NEMO, however, we used a pre-stablished configuration of it. You may want to explore how to configure it as you want to obtain a deeper understanding of this tool.

If you are interested in learn how to modify your NEMO configuration, you can go to the [setting up NEMO](https://github.com/NOC-MSM/Belize_workshop/wiki/Setting-up-NEMO) section of this repository!

***

## Learn more about ocean modelling!

If you are interested in learning more about the process of ocean modelling, you can continue learning by watching the video Ocean Modelling: An Introduction for Everybody, by Dr. Stephanie Waterman:

[![Ocean Modelling: An Introduction for Everybody (Dr Stephanie Waterman)
](https://img.youtube.com/vi/dWCSVVQYV_4/0.jpg)](https://www.youtube.com/watch?v=dWCSVVQYV_4 "Ocean Modelling: An Introduction for Everybody (Dr Stephanie Waterman)")

***

## Get started with PyNEMO!

PyNEMO are a set of python tools to generate the necessary input files for NEMO. It is still in development, but you can use it for loads of things already!

If you are interested, you can start by checking the [Github repository of this project](https://github.com/NOC-MSM/PyNEMO).

***

## Interested in PARCELS?

PARCELS has a lot of different functions you can explore and try! (it is not limited to NEMO interactions).

Learn more about PARCELS in its [official website](https://oceanparcels.org/).

***

## Try the NCO toolkit!

NCO is a toolkit to manipulate and analyze data stored in netCDF-accessible formats, giving us a different way to visualize the data available in our NC files generated in NEMO.

This toolkit makes the metadata visualization an easier task in comparison to other visualization tools, such as IDV.

The installation of NCO in Anaconda can be done with the codeline:

`conda install -c conda-forge nco`

And, once installed, you can use the command:

`ncdump -h [your netCDF file name]`

to visualize all the metadata of your file.

If you want to learn more about the NCO toolkit, visit its [official website](http://nco.sourceforge.net/).

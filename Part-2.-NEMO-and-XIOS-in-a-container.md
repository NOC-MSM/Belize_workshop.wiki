### With Docker ready to go, it's time to start with the NEMO and XIOS server installation.
### Don't worry if you have never worked or heard of NEMO or XIOS before, in this tutorial we will explain you all you need to know to start working with them! Let's start!

***

## What are NEMO and XIOS?

### About NEMO...
As explained in the introduction to this tutorial, the Nucleus for European Modelling of the Ocean (NEMO) is a modelling framework for research activities and forecasting services in ocean and climate sciences, developed by a European consortium. 
NEMO has 3 main components:
* NEMO-OCE, for ocean thermodynamics models.
* NEMO-ICE, with brine inclusions and subgrid-scale thickness variations.
* NEMO-TOP, for tracers transport modeling and biogeochemical processes.
If you want to learn more about NEMO, refer to its [official website](https://www.nemo-ocean.eu/#).

### About XIOS...
XIOS, standing for XML-IO-Server, is a library dedicated to I/O management in climate codes. 
The objective of XIOS is to simplify the I/O management in codes by reducing the number of subroutines in them. It is extensively used in the NEMO ocean framework. 

*Information retrieved from [XIOS - ESIWACE](https://www.esiwace.eu/services/support/sup_XIOS)*

***

## Installing NEMO and XIOS...
For this workshop we will be using both, NEMO and XIOS. Just as in Part 1, you will have two options to obtain the necessary files: you can either, download a pre-build of the NEMO and XIOS files, or build your own executables (whichever option you decide, the result will be the same).

Before starting with NEMO and XIOS, let's setup our project space and download other files we will need later. To do this, let's open a **bash** console and type this:

`cd $HOME`

`git clone https://github.com/NOC-MSM/Belize_workshop.git`

The code above will download the Belize_workshop repository into your root folder. From now on, everything we do will take place inside this new **Belize_workshop** folder, so you might want to make a quick access icon to it. 

**You only have to follow one of the next options. The result is the same in both options and once ready, you can proceed to Part 3.**

* Option A) Download pre-build executables.
1. Open your Docker Desktop/Toolbox console.
2. Create a compatible Docker environment that matches the environment in which the NEMO and XIOS executables were built (~424Mb download necessary):
`docker pull debian:jessie
docker pull jelt/nemocompile:firsttry`
3. Run the Docker container you just pulled:
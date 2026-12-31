[Back to ESM Main page](ESM_Main.md)

# Earth System Modelling - GEOGM0075

## Session 1

In this session we will aim to submit and run your first simulations with HadCM3!

The overall process is:

(1) Set up a model simulation on the Unified Model User Interface (UMUI), and transfer the necessary data onto the High Performance Computing (HPC) machine, i.e. BluePebble:  
[Getting_started_with_HadCM3_umui](Getting_started_with_HadCM3_umui.md)

(2) Compile the model (i.e. convert the model code, written in Fortran, into a machine-readable executable file):
[Getting_started_with_HadCM3_compilation](Getting_started_with_HadCM3_compilation.md)

(3) Submit your simulation:
[Getting_started_with_HadCM3_submission](Getting_started_with_HadCM3_submission.md)

While your job is queueing/running in step (3) above, this is a good opportunity to take a look at the model source code itself.  You can access the code while the model is compiling in the '~/dump2hold/code' folder on BluePebble, but when the compilation is finished the code is zipped up automatically and moved to the `~/dump2hold/[JOB_ID]/dataw/comp_[JOB_ID].tar.gz` file, so we will need to unzip it first. Copy the zipped file to a new directory 'code' in your home directory, and then unzip it there: `tar xvf comp_[JOB_ID].tar.gz` .  You can ignore/remove the '.o' files - the key model source code is the '.f' files, written in FORTRAN.  Have a quick look at some of the code, and see if you can make any sense of it!

A good place to start is the file `consc1a.f`, as this is a relatively simple one.  It represents the process in which atmospheric aerosol is removed by rainfall.  It takes as input the 3-dimensional aerosol field, the rain-rate, and the convective cloud top, and outputs an updated aerosol field in which some of the aerosol below the cloud-top is removed. **For a precipitation rate typical of a convective storm, of 20 mm/hour, what fraction of the aerosol remains after a single timestep (15 minutes)?  What fraction of the aerosol remains if the rainfall continues at this rate for a whole day?**

Another is `unesco.f`.  This calculates the 'equation of state' of the ocean.  In other words, given an ocean temperature and salinity it calculates the density of water.  It codes up the equation given in Miller et al, 1980, Deep-Sea Research, 27A, p255-264.  Available on page 92, equation 4 of this pdf: [Miller et al](https://www.jodc.go.jp/info/ioc_doc/UNESCO_tech/047363eb.pdf).  **Has the equation been coded up correctly?  What are the implications of this?**
  
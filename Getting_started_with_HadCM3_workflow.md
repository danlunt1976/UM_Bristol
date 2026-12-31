[Back to HadCM3_user_notes](HadCM3_user_notes.md)

# Introduction
Below is a full description of the HadCM3 workflow from start to finish, following an example experiment. Before going through this example, make sure that you have completed all of the setup steps listed in [Getting_started_with_HadCM3_setup](Getting_started_with_HadCM3_setup.md).

# Overall Process

The HadCM3 workflow described through the remainder of this page can be summarised in the following steps:

1. **Prepare Experiment and Job and Copy to HPC machine**
Prepare an Experiment and Job, using the umui (on puma). The umui is a data base which contains all the information about a particular simulation. The umui creates a 5 letter code which becomes the Job name and is used in all following work. In UM terminology, the 5 letter is called the RUNID. Once the Job is prepared, there is a button on the umui which processes the job. This creates a folder (in $HOME/umui_jobs/RUNID on puma) with a set of files that will control the running of the model, based on the information in the umui database. We must transfer this folder onto the HPC machine where we run the job.
[Getting_started_with_HadCM3_umui](Getting_started_with_HadCM3_umui.md)

3. **Compile executable**
On the HPC machine, we first must create an 'executable' file for the model itself. We do this be submitting the job to 'compile' the code (which is mainly in Fortran) into an executable. It is this executable that we will run. Creating the executable can take between an hour and 12 hours to complete.
[Getting_started_with_HadCM3_compilation](Getting_started_with_HadCM3_compilation.md)

4. **Submit simulation**
Once the executable is created, we can then submit the job to run the model itself. All HPC machines are shared and jobs can be submitted to a number of different queues, depending on the length of the simulation and whether it is a test or full run. Most machines have time limits varying from an hour of cpu time up to 14 days. However, the run may take a long time (up to several months) and will often therefore multiple continuation submissions.
[Getting_started_with_HadCM3_submission](Getting_started_with_HadCM3_submission.md)

5. **Transfer Data**
Whilst the model is running, it is outputting the “weather” data and this can rapidly grow to very large quantity of data. Most HPC machines do not have large data storage areas so we need to transfer the data back to our BRIDGE servers.   This is done automatically, following a few setup steps. A script will download all “old” output files (i.e. those no longer needed by the simulation) and will also convert them from UM format to netcdf format. To do this you need to:

- Create an entry in our BRIDGE database of UM simulations, and create a copy of the ancillary files (these are files used to setup land sea mask, orography). These two steps are controlled by webpages.
- Add the RUNID to a file called $HOME/bin/ftp_sh.bc4.params (or equivalent)

6. **Tidy Experiment and Output**
When the simulation is finished, you need to download the remaining files, using a script called tidy_expt. You may also want to run another script (fill_gaps_new01) to check that no file is missing.

7. **Create Climate Files**
Finally, you need to process the files to produce the climate means and other diagnostics. This is also controlled by a webpage.


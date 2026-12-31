[Back to HadCM3_user_notes](HadCM3_user_notes.md)

# Introduction
Below is a full description of the HadCM3 workflow from start to finish, following an example experiment. Before going through this example, make sure that you have completed all of the setup steps listed in [Getting_started_with_HadCM3_main](Getting_started_with_HadCM3_main.md).

# Overall Process

The HadCM3 workflow described through the remainder of this page can be summarised in the following steps:

1. **Prepare Experiment and Job**
Prepare an Experiment and Job, using the umui (on puma). The umui is a data base which contains all the information about a particular simulation. The umui creates a 5 letter code which becomes the Job name and is used in all following work. In UM terminology, the 5 letter is called the RUNID.

2. **Copy to HPC machine**
Once the Job is prepared, there is a button on the umui which processes the job. This creates a folder (in $HOME/umui_jobs/RUNID on puma) with a set of files that will control the running of the model, based on the information in the umui database. We must transfer this folder onto the HPC machine where we run the job.

3. **Compile executable**
On the HPC machine, we first must create an 'executable' file for the model itself. We do this be submitting the job to 'compile' the code (which is mainly in Fortran) into an executable. It is this executable that we will run. Creating the executable can take between an hour and 12 hours to complete.

4. **Submit simulation**
Once the executable is created, we can then submit the job to run the model itself. All HPC machines are shared and jobs can be submitted to a number of different queues, depending on the length of the simulation and whether it is a test or full run. Most machines have time limits varying from an hour of cpu time up to 14 days. However, the run may take a long time (up to several months) and will often therefore multiple continuation submissions.

5. **Transfer Data**
Whilst the model is running, it is outputting the “weather” data and this can rapidly grow to very large quantity of data. Most HPC machines do not have large data storage areas so we need to transfer the data back to our BRIDGE servers.   This is done automatically, following a few setup steps. A script will download all “old” output files (i.e. those no longer needed by the simulation) and will also convert them from UM format to netcdf format. To do this you need to:

- Create an entry in our BRIDGE database of UM simulations, and create a copy of the ancillary files (these are files used to setup land sea mask, orography). These two steps are controlled by webpages.
- Add the RUNID to a file called $HOME/bin/ftp_sh.bc4.params (or equivalent)

6. **Tidy Experiment and Output**
When the simulation is finished, you need to download the remaining files, using a script called tidy_expt. You may also want to run another script (fill_gaps_new01) to check that no file is missing.

7. **Create Climate Files**
Finally, you need to process the files to produce the climate means and other diagnostics. This is also controlled by a webpage.


# Detailed workflow
## 1. and 2. Prepare Experiment and copy to HPC machine

You will first prepare the Experiment and Job in the UMUI (Unified Model User Interface), and then copy over to the High Performance Computing (HPC) machine on which you will run the model:
[Getting_started_with_HadCM3_umui](Getting_started_with_HadCM3_umui.md)


## 3.  Compile executable

The model code itself is written in language FORTRAN. This has to be “compiled” before it can be run. To compile, on BlueCrystal, type:
	`~ggpjv/swsvalde/bin/clustersubmit -s y -q veryshort -r bc4 -P [PROJECT_CODE] [JOB_ID]`
	...where \[PROJECT_CODE\] is the code you used when you applied for BlueCrystal.

Whilst the code is compiling type `cd ~/dump2hold/[JOB_ID]/code`, and then try `ls -lrt`a few times and you will see the compilation progressing. After a few minutes the compilation will finish, and the contents of the code directory will be zipped up and moved. When this happens: `ls ~/dump2hold/[JOB_ID]/dataw`...
...if you have a file in that directory called “Hadley4.5.exec”, then all is good!!!

## 4. Submit simulation

To submit the actual job, on BlueCrystal:
`~ggpjv/swsvalde/bin/clustersubmit -s y -c n -a y -r bc4 -q veryshort -p 7x4 -P [PROJECT_CODE] [JOB_ID]`

on BluePebble:
`~ggpjv/swsvalde/bin/clustersubmit -s y -c n -a y -r bp14 -q short -p 6x4 -P GEOG030184 [JOB_ID]`

You can check the status of your job in the queue of the supercomputer by typing:
`myqs1`

You may see your job near the bottom of the list. The “Q” means it is queuing (unless you are lucky and it has started already, in which case it will be “R”). Once your job starts running (this could take anything from a few seconds to a few days, depending on the queues on the machine), the output will appear in your `~/dump2hold/[JOB_ID]/datam` directory on BlueCrystal.

The files that appear have the following naming convention: `[JOB_ID][s]@[t][d]` where \[s\] can be “a” or “o” depending on if this is an atmospheric or ocean variable respectively, \[t\] can be da, pc, pd, pf, or pg depending on whether this is a restart, atmospheric dynamics, atmospheric physics, ocean surface, or ocean depth variable respectively. \[d\] is a date stamp with a format that depends on the file type, but note that the year has an odd convention: it will be of the form e.g. i49, where the initial letter (i in this case) represents the century, and 49 the year.

All files are produced once every month, except for pg files that are produced once every year. So, for my 10 year simulation I have 120 da,pc,pd,pf,pg files, and 10 pg files (total = 610 files); check by going to `~/dump2hold/[JOB_ID]/datam` and running:
`ls -1 | wc -l`

Once you have the correct number of files, your job will disappear from the queue, and your job is finished.

**For more information about the clustersubmit script, see [Documentation for clustersubmit](Documentation_for_clustersubmit.md)**

## 5. Transfer Data


## 6. Tidy Experiment and Output


## 7. Create Climate Files



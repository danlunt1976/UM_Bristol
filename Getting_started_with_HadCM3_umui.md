[Back to HadCM3_user_notes](HadCM3_user_notes.md)  
[Back to ESM Main page](ESM_Main.md)

## Prepare your simulation in the UMUI

### Introduction to the UMUI

The Unified Model User Interface (UMUI) is the tool that we use to set up UM simulations, including HadCM3.  It also acts as a database of nearly all UM simulations ever carried out, because when you set up a simulation, it is saved in the database.  This can be very useful for retrieving old simulations setups, and for collaborating with others.

To access the UMUI, log on to PUMA2.  Note that you must have Xming running for the following to work; Xming allows a remote machine to send windows to your desktop.

On PUMA2, type: 
`umui &`   
(the & sign puts the user interface in the background, so you can continue to type at the command line).

A grey Graphical User interface (gui) should pop up. If it doesn’t then check that Xming and putty are correctly set up.

First, we will find simulations from some of the standard HadCM3 model configurations described in the [Valdes et al (2021) GMD paper](https://www.geosci-model-dev.net/10/3715/2017/gmd-10-3715-2017.html) that describes the Bristol version of HadCM3. They are all owned by user swsvalde.

Click on: "Search / Filter", and set the "Owner" option to be ```swsvalde,[USER]```

Where ```[USER]``` is your username on puma.  This will show your Experiments, and those owned by swsvalde.  In the UMUI, an 'Experiment' is a folder that contains a number of 'Jobs'.  A Job is the same as a model simulation. To view the Jobs in an experiment, click on the folder symbol. 

To view a swsvalde-owned Job of your choosing, highlight the Job and then click on "File / Open read only"
*Note: Make sure that only the Job you want to view is highlighted, as otherwise it will open lots of Jobs*

You can now explore different sections of the UMUI to see how the Job has been set up (e.g. to see which gravity wave drag scheme is used, look under: Model Selection --> Atmosphere --> Scientific Parameters and Sections --> Section by section choices --> Gravity wave drag. Click on the green square to open a new window with containing information about the gravity wave drag scheme.).  Have an explore through different sections and different jobs, to get a flavour of what model options/configurations are available.  You can use the “Difference” function to explore the difference between two simulations. Highlight both jobs you want to compare, and then go to:
"Job / Difference / Long / No"


### Setting up a simulation
In this example, we will be using the 'tdaag' job (i.e. Job 'g' from the experiment 'tdaa') as a starting point. It is very rare to create a new job from scratch, you will always copy an existing job and then make changes from there.

To first create an empty experiment folder, click on: "Experiment / New"
Enter an experiment description (remember that an Experiment is a folder of Jobs), and you will automatically be given a unique code for your folder. In my case, I created a new experiment with the name xqgf.

To copy an existing Job into your Experiment folder, highlight the destination Experiment folder, and also highlight the Job to copy from. Then click on: "Job / Copy". Choose an identifier (i.e. the last character of the job name) for the new Job.  In my case, I have now created a new job called xqgfa which is a direct copy of tdaag.

*Note: you may also wish to make a second copy to edit, keeping your first copy as an identical replica of the standard run, but that is up to you. In my case, I created a fresh copy - xqgfb*

You can now make changes to your job - In this example we will be changing the length of the run.

Highlight your Job and click: "File / open read write"

Now go to: "Model Selection / Sub-Model Independent / Start Date and Run Length Options".
In this window the 'Target run length' is set to 100 years and 1 month (*Note: the extra month ensures a complete final year as the simulation is set to start on the 1st December*). Change this to 1 year and 1 month to bring the end date up to the end of 2016 (the start date is 1st December 2015).

Click on "Close" at the bottom of the window, and then "Save" at the bottom of the Job window. Your job is now saved in the UMUI database.  Use the 'difference' function as described above to check the changes that you have just made.  *Note: This is a very useful way to compare Jobs and double check that they are doing what you think they are doing!!*    

We now need to create a set of files that will be used to start the simulations running on the HPC machine.  To output these model files, open your Job again, and click on "Process" at the bottom of the window.

Close the UMUI, and return to your PUMA2 Linux terminal. If you now look in your umui_jobs directory (i.e. `ls ~/umui_jobs`) you will see a new directory with the same name as your new Job (i.e. ```~/umui_jobs/[EXP]``` ; in my case `~/umui_jobs/xqgfb`). If you look within this new directory, you will find the overarching files that are used to initialise and run and the model.  

You have now set up your first model simulation!!

### Copy umui_jobs/\[EXP\]to the HPC machine

The folder created by the umui, i.e. ```~/umui_jobs/[EXP]``` , needs to be transferred to the HPC machine on which you will run your simulations. 

To do this, log into the HPC machine (e.g. bluepebble) and first ensure that you have a directory 'umui_jobs' in your home directory on that machine.  

Assuming that you have key-pairs set up between the HPC machine and Cirrus, and that you have set up a link in your Cirrus home directory pointing to your PUMA2 umui_jobs folder, then type:
`scp -i ~/.ssh/id_rsa_cirrus -rp login.cirrus.ac.uk:umui_jobs/[JOB_ID] ~/umui_jobs/`
(you will be asked for your passphrase and MFA)

You should now have the Job folder on the HPC machine.

#### Note:
If you are a PhD student or postdoc, and have set up your accounts in the usual way for our BRIDGE research work, then you can do this more efficiently by not using the `-i ~/.ssh/id_rsa_cirrus` option.  However, if you have set up your key pairs to Cirrus from the BRIDGE machines, you may need to first copy over the files onto the BRDGE machines first, and then onto the HPC machine, e.g. using:
`scp -rp ~/umui_jobs/[JOB_ID] bp14:umui_jobs`




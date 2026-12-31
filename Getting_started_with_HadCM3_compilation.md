[Back to HadCM3_user_notes](HadCM3_user_notes.md)

# Compiling the model

The UM code itself is written in a computer language called FORTRAN. This has to be “compiled” before it can be run, to form an 'executable' which will run on the HPC machine, e.g. bluepebble. 

To compile the code and create the executable, log into the HPC machine, and type:  
`~ggpjv/swsvalde/bin/clustersubmit -s y -r bp14 -P [PROJECT_CODE] [JOB_ID]`  
where \[PROJECT_CODE\] is the code you used when you applied for an account on BluePebble, and \[JOB_ID\] is the name of your Job.

Whilst the code is compiling, type `cd ~/dump2hold/[JOB_ID]/code`, and then try `ls -lrt`a few times and you will see the compilation progressing. After a few minutes the compilation will finish, and the contents of the code directory will be zipped up and moved. When this happens, have a look in the dataw directory: `ls ~/dump2hold/[JOB_ID]/dataw`  
...if you have a file in that directory called “Hadley4.5.exec”, then the code has correctly compiled and all is good!!!

If you have trouble compiling, then you can search for any issues in the '.leave' file.  The .leave file is a text file produced when you compile or run the model.  You can look for the latest .leave file by typing `ls -lrt` in the `~/um/umui_out` directory on the HPC machine.

**For more information about the clustersubmit script, see [Documentation for clustersubmit](Documentation_for_clustersubmit.md)**



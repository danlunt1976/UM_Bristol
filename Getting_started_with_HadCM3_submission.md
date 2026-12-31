[Back to HadCM3_user_notes](HadCM3_user_notes.md)

# Submitting a simulation

To submit the actual job, on BluePebble type:

`~ggpjv/swsvalde/bin/clustersubmit -s y -c n -a y -r bp14 -q short -p 6x4 -P [PROJECT_CODE] [JOB_ID]`

where \[PROJECT_CODE\] is the code you used when you applied for an account on BluePebble, and \[JOB_ID\] is the name of your Job.

You can check the status of your job in the queue of the supercomputer by typing:
`myqs1`

You may see your job near the bottom of the list. The “Q” means it is queuing (unless you are lucky and it has started already, in which case it will be “R”). Once your job starts running (this could take anything from a few seconds to a few days, depending on the queues on the machine), the output will appear in your `~/dump2hold/[JOB_ID]/datam` directory on the HPC machine.

The output files that appear in the datam directory have the following naming convention: `[JOB_ID][s]@[t][d]` where `[s]` can be “a” or “o” depending on if this is an atmospheric or ocean variable respectively, `[t]` can be da, pc, pd, pi, pf, or pg depending on whether this is a restart, atmospheric dynamics, atmospheric physics, land surface, ocean surface, or ocean depth variable respectively. `[d]` is a date stamp with a format that depends on the file type.  Note that in older simulations the year had an odd format convention: it was of the form e.g. i49, where the initial letter (i in this case) represents the century (a=11, b=12, ..., i = 19, etc.), and 49 the year.

All files are produced once every month, except for pg files that are produced once every year. So, for a 10 year simulation there would be 120 da,pc,pd,pi, and pf files, and 10 pg files (total = 610 files); check by going to `~/dump2hold/[JOB_ID]/datam` and running:
`ls -1 | wc -l`

Once you have the correct number of files, the simulation is complete and your job will disappear from the queue.

**For more information about the clustersubmit script, see [Documentation for clustersubmit](Documentation_for_clustersubmit.md)**

#### Note:
If you are running on a HPC machine that is not BluePebble, then the options to your clustersubmit script will be different from those above. See for example on [BC5](BC5_running.md) .


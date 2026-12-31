[Back to ESM Main page](ESM_Main.md)

# Earth System Modelling - GEOGM0075


## Preparation

In preparation for the first session, it will be very useful for you to carry out some preparatory work.

The preparatory work is in 3 stages:  

(1) Obtaining an account on the UoB supercomputer, BluePebble  
(2) Learning some Linux commands (an operating system used by all climate modellers)  
(3) Obtaining other accounts, and setting up your accounts  


### Obtaining a BluePebble account
Follow the instructions here to obtain an account on BluePebble: [Obtaining_accounts_Bluepebble](Obtaining_accounts_Bluepebble.md).  When asked for a code to join a particular project, use GEOG038665.  In the 'comments' box, state that you are on a taught MSc course, led by Dan Lunt, and will be running the HadCM3 model.

### Learning some Linux
It is really important that you learn some basic Linux before going any further:
[Getting started with Linux](Getting_started_with_HadCM3_Linux.md)

### Obtaining other accounts, and setting up your accounts
You will also need to obtain accounts on two external machines, cirrus and PUMA2.  PUMA2 hosts the UK-wide database of all HadCM3 simulations, so that you can run the "Unified Model User Interface", and Cirrus is a 'gateway' to PUMA2:  You can find out how to obtain an account on Cirrus, and how to login here: [Obtaining_accounts_cirrus](Obtaining_accounts_cirrus.md) , and on PUMA2 here: [Obtaining_accounts_puma2](Obtaining_accounts_puma2.md) .  

We will also need to do some basic setup on your BluePebble and Cirrus and PUMA2 accounts.

Firstly, log in to BluePebble, and type: 
`~ggpjv/swsvalde/etc/setup_system`
Press return (default yes) for all questions.

Secondly, log in to Cirrus, and type:
`ln -s /mnt/cephfs/ceph01/site-home/home/n02/n02-puma2/[USER]/umui_jobs`
where `[USER]` is your username.  This sets up a link in your Cirrus home directory pointing to your PUMA2 umui_jobs folder (which doesn't exist yet, but will later!).

Thirdly, log in to PUMA2 from Cirrus, and type:
`~swsvalde/etc/setup_system`
Press return (default yes) for all questions.

Once you have done all this, if you type `umui &` on PUMA2, then a grey-coloured gui (the 'UMUI') should appear.  If this happens, and the UMUI menus are all readable and click-able, then all is good and you have finished your preparation!

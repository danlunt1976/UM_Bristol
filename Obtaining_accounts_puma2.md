[Back to HadCM3_user_notes](HadCM3_user_notes.md)
[Back to ESM Main page](ESM_Main.md)
# Obtaining an account on PUMA2

”puma2” is the machine that holds a database of (almost) all Met Office Unified Model (UM) climate simulations ever carried out in universities in the UK.  It is also the machine on which we set up simulations.  puma2 is part of the Archer(now Cirrus) national computing resources. To get access to puma, you need to have an account on archer2(now cirrus). Instructions for access the system are here: [https://cms.ncas.ac.uk/puma2/](https://cms.ncas.ac.uk/puma2/) (although these are currently for via archer2, not via cirrus).

I would strongly recommend that you choose the same username on puma/archer/cirrus as at Bristol. It makes life simpler.

In order to access the system, you need to create a ssh-key from one of our servers. The new system allows multiple such keys. I would suggest you do this on bluecrystal but also on our BRIDGE servers. To create the key, on bluecrystal and/or BRIDGE server type:

`ssh-keygen -t rsa -f ~/.ssh/id_rsa_puma2`

The resulting key needs to be sent to archer(cirrus), following the instructions in the NCAS website above.

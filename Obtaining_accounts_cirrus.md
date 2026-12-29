[Back to HadCM3_user_notes](HadCM3_user_notes.md)
[Back to ESM Main page](ESM_Main.md)
# Obtaining an account on Cirrus


You can apply for a Cirrus account through the SAFE system ([https://safe.epcc.ed.ac.uk/](https://safe.epcc.ed.ac.uk/ "https://safe.epcc.ed.ac.uk/")).  

You will first need to register on SAFE by clicking on the 'Create an account' link.

Once registered and this is approved, login in to SAFE with your SAFE credentials.

Go to Login accounts → Request login account, select the "n02" project and click Next.  Then choose "Cirrus" as the machine and click Next.  
  
Choose your username - things will be a lot easier if you use the same username as your UoB account (and the same username as your Archer2 account if you have one).

Upload an 'SSH public key', created on the machine that you wish to log in from (e.g. bluepebble or holocene4).  To do this:
* first create a public key on the machine you wish to log in from.  For example, when logged into holocene4/bluepebble, type: ```ssh-keygen -t rsa -f ~/.ssh/id_rsa_cirrus``` and then your passphrase.  This creates a file 'id_rsa_cirrus' in your ~/.ssh directory.
* You now need to transfer this file from the Linux machine to your PC,in order to then upload it to SAFE.  The easiest way of doing this is to use the Windows application WinSCP on your UoB PC.  This allows you to explore your files on the Linux machine, and to drag-drop files from the Linux machine to your UoB PC. 

Once your account on Cirrus is approved, you need to log into SAFE, go to USER@eidf under 'Login accounts', and set up a multi-factor-authentication (MFA) token (e.g. using Microsoft Authenticator on your mobile phone).  

Once you have done all this, to actually log in to Cirrus, you can simply type: ```ssh -Y login.cirrus.ac.uk -i ~/.ssh/id_rsa_cirrus``` from the Linux machine (assuming you named your public key id_rsa_cirrus as above).  

More details are here: [https://docs.cirrus.ac.uk/user-guide/connecting/](https://docs.cirrus.ac.uk/user-guide/connecting/). 

If you have any questions please raise a ticket on the NCAS-CMS helpdesk: [https://cms-helpdesk.ncas.ac.uk/](https://cms-helpdesk.ncas.ac.uk/ "https://cms-helpdesk.ncas.ac.uk/")  

  

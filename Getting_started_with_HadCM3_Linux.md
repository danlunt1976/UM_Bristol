[Back to HadCM3_user_notes](HadCM3_user_notes.md)  
[Back to ESM Main page](ESM_Main.md)

# Getting started with Linux


## Logging in and simple linux commands

Linux is an “operating system”, a bit like Windows, but it less “point and click” than Windows and is much more powerful and efficient in term of automating tasks and manipulating files.  All serious computer programmers, including climate modellers, use Linux! 

You can learn some basic Linux, without even logging into any UoB machines, by following some online tutorials with online Linux environments, for example:
https://linuxsurvival.com/
and some are very detailed and, although very good, will likely teach you much more than you need to know, for example:
https://www.netacad.com/courses/linux-unhatched

You can also learn some Linux by logging into one of the UoB machines, for example bluepebble. Logging on to Linux machines is usually done through a text (command line) interface called SSH.  We generally use a Windows program called "PuTTY" to access the SSH interface.  PuTTY should already be installed on your UoB PC.  

Open PuTTY (via ‘Start > All Programs > PuTTY’). Fill in the host machine name on the first screen: bp1-login04.acrc.bris.ac.uk . To view pop-up windows sent from the host screen, you need to set up ‘forwarding’. On the left click the ‘+’ symbol next to SSH, then select X11. Tick the box to ’Enable X11 forwarding’.  Also, to make use of useful colour-coding of files and directories, on the left-hand menu click on ‘Colours’ and put a tick in the box next to ‘Use system colours’.  Then click Open at the bottom of the window. When prompted enter your UoB username. The password is the same as your UoB password (note that no symbols appear when you type your password).

Once you have logged in, you will automatically be in your ‘home’ directory, and you should see the command-line prompt, something like: ```bp1-login04$```

Linux requires commands to be typed at the command line (followed by the Return key). An example is `ls` which will bring up a listing of all the files and folders in the current directory. At the moment, you will have no files, so this command will produce no result. Before you start installing and running HadCM3, it is important to get used to some simple Linux commands. Work through ‘Tutorial 1’ here: [http://www.ee.surrey.ac.uk/Teaching/Unix/](http://www.ee.surrey.ac.uk/Teaching/Unix/) , and ensure that you are happy with listing, making, and moving between directories. Also try removing them (`rmdir DIRECTORY_NAME`).


## Accessing pop-up windows

In order to use a standard Linux text editor, emacs (see below), as well as to use the "Unified Model User Interface", you will need to allow 'gui's (graphical user interface, i.e., windows-type) programs to display through an environment called X11. 

The program ‘Xming’ (the X11 environment for Windows) should already be installed on your UoB PC.  If not, you could try logging into the student remote desktop, instead of directly via your PC:
[https://www.bristol.ac.uk/it-services/advice/homeusers/remote/studentdesktop](https://www.bristol.ac.uk/it-services/advice/homeusers/remote/studentdesktop), and access PuTTY and Xming from there.

First start Xming running by searching for it on your PC and starting it.  If this is running correctly, the Xming icon will appear on the right of the windows taskbar.

If all is running correctly then if you type ```xclock &``` at the Linux ssh command line, then a clock window should pop-up on your screen (the ```&``` symbol puts the Linux command in the background and allows you to type other commands.  If you forget the ```&``` symbol then you will need to 'escape' by typing ```CTRL-c``` before typing any other commands, and the clock will close).

#### Note: 
The version of Xming on the standard UoB machines does not always work correctly.  As such, you may need to install the free Xming package that can be found at:
[https://sourceforge.net/projects/xming/files/Xming/6.9.0.31/Xming-6-9-0-31-setup.exe/download](https://sourceforge.net/projects/xming/files/Xming/6.9.0.31/Xming-6-9-0-31-setup.exe/download)
and also download and install the Xming fonts:  
[https://sourceforge.net/projects/xming/files/Xming-fonts/7.7.0.10/Xming-fonts-7-7-0-10-setup.exe/download](https://sourceforge.net/projects/xming/files/Xming-fonts/7.7.0.10/Xming-fonts-7-7-0-10-setup.exe/download)

## Editing text files using emacs

Under Windows, the most ubiquitous text editor is Microsoft Word.  However, Word is not available on Linux machines, and in addition it adds a huge amount of spurious meta-data to files that (a) waste space and (b) are not needed for most files you will write under Linux, such as simple scripts.  As such, Linux programmers use other text editors.  Some of these are quite 'hardcore', such as 'vi' or 'nano'  in that they look nothing like Word, and require you to learn lots of key shortcuts, but are very fast and efficient.  However, I recommend that you start by using 'emacs', which is good for beginners.   


## Finally...

**Before going any further, try the online courses and activities above, until you feel that you are confident using Linux.  In particular, make sure that you can write and edit text files using emacs, move around your directory structures, copy files, move files, and delete files, as these are all needed to be able to run the UM.**

Note that the ACRC also provides some training courses and tutorials, including HPC, Linux, Python and R, etc.  If you are interested then you can take a look here: [ACRC Training](https://www.bristol.ac.uk/acrc/training/)





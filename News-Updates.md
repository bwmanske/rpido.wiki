## Nov 13 2019

I'm adding a page to this wiki for some explanation on directories for the project.

I have removed the -t template option.  If the template directory exists then it will be used.  For more information see the Project Directories wiki page.

I have removed some repetitive code sections thinking I was simplifying it.  Although now shorter, it is probably harder to understand.  Should scripts be written to simplify understanding of the function over any kind of optimization?  Anyone want to tell me their best practices for writing scripts?

VNC is still not working. I'm thinking I may need to make my own startup service to make some changes.

Last thought, this version hasn't had much testing.

## Oct 29 2019

A lot of effort has gone into updating the wiki for this project.  I will continue to work on it. Please check it out.

## Oct 27 2019

Added the ability to add users.  Users can be created with passwords and sudo privileges. Look in the example config for more.

I also added code to create a wifi config file, set the country code, keyboard. The code for this is very simple now but I don't really know what is required for other locals. I welcome any and all suggestions.

The VNC server RealVNC isn't working yet. I set up the files but they were reinitialized on the first run. I have confirmed that it will work. I'm looking into other ways of making it work.

## Sept 13 2019

Removed the -k option to keep the file system mounted.  Same for the option to specify a command to run on the command line.  For this type of stuff use the -s option to open a shell as root in the root folder.  This will allow you to execute the commands you would have put on the command line.  The shell will stay open until you type exit.

The config script is now copied to the mounted file system and it executes.  It changes to the dir where the script is run from and then loads the config script.

Added validation for the script. If some values are not found or are wrong you will get a descriptive error.

Info for the config is now being loaded properly but no code for actually changing options is in place yet.

## Sept 12 2019

The structure for the config files and the multi host names is in place and working. When selecting host count -H now multiple copies of the image files will be created with the requested host name and the suffix.

I am now working on the structure that it takes to copy the config and target script file to the image / SD card and run it from the chroot command.

## Sept 7 2019

I have concentrated on adding config file support -c takes a number parameter 1 to 9. The file rpido-config1.sh (for example) will have a main function that echos the description to the console and has functions containing the items to configure.  The 0 parameter will look for each of these files and execute them so that the descriptions are shown along with the config number.  If there are no files present, then a rpido-configX.sh file will be created as a template for numbering, adding a description and picking options.

I have also added a host count -H right now the allowable values are 2 thru 9.  If working with images -i and specifying a hostname -h name and not wanting to keep the file system open -k then the specified hostname will have a number as a suffix.  The image file's name will also have the same suffix number and the specified number of files will be created.  So if making a cluster you can have the same base hostname for each computer.

URL / Rasbian version selection was added as an option -u with an parameter for chosing the full, normal and lite versions of rasbian to download.  This parameter defaults to normal if not specified. The choice will be overwritten by the value in a config file if you use the -c option.

Right now, this is my plan.  Basic options can be set on the command line. If what you want is to grab the latest version and write it to a card a config file will not be needed. Using a config file will allow over riding those options. The config file will be read (if used) and the image prepared. The emulator will be copied to the image to allow running programs. A config script and the rpido-target.sh file will be copied to the image and then chroot to run the script.  This should allow configuration of hardware devices, setting up SSH, wifi, VNC, and other Raspberry Pi hardware.  A template directory and -t will allow you to copy files to the file system for things like adding SSH keys, setting bash alias, etc...

## Aug 28 2019

My work on a project requiring the use of several raspberry pis lead me to the want an easy way to set up an image before ever inserting it into the Pi.

I found the article:
[SET UP A HEADLESS RASPBERRY PI, ALL FROM ANOTHER COMPUTER’S COMMAND LINE](https://hackaday.com/2018/11/24/set-up-a-headless-raspberry-pi-all-from-another-computers-command-line/)

Peter Lorenzen deserves credit for his very efficient shell script
Trying to get to [the page](http://peter.lorenzen.us/linux/headless-raspberry-pi-configuration) it never responded. So I went to [The Way Back Machine](https://archive.org) to get the [archived page](https://web.archive.org/web/20190131013305/http://peter.lorenzen.us/linux/headless-raspberry-pi-configuration) Using the final snapshot of this page is where I started.

I don't know if I got the latest version of the code. I decided to build a VMware Debian 10 machine with the Cinnamon desktop. I don't know what he used. This script would no longer run. The Raspberry Pi website obviously changed so in this initial version I:

- fixed the redirect

- I workedaround some problems with curl

- used awk to search for the name in the redirect

- I changed some of his defaults

- added more error checking and comments

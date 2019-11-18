### Directory setup

This is how to set up the project.  In the home directory, create a "rpdio" folder and place the project files in it. Running the script from any folder is allowed.

* configX - config folders are created upon usage of a non-existent config. See the command line page. It can be manually created if necessary.
* DISTROS - this folder gets created first time a file is downloaded.  All downloads are placed here. Using the -f option will look for the file to be used here.
* sdcard - this folder is created as the mount point if writing an SD Card.  It is created automatically. It is not deleted when finished.
* template - The template folder deserves it's own section below.

This is the layout:

    home directory
        rpido
            config1
                template
                    <template options see below>
            config2
                template
                    <template options see below>
            DISTROS
            sdcard
            template
                1-skel directory
                2-user names directories
                3-binary directories

### Template directories

The "template" directories are optional.

* skel

The "skel" directories

* user names

Valid user names are 

* binary

Binary directories are "etc", "bin", "sbin". 

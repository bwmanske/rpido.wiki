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

The "template" directories are optional. A "template" folder in "rpdio" is for use when no config is selected. A "template" folder inside a "configX" is dedicated to that config.

* skel

The "skel" folder contents is created in each user's home folder. It's use is optional.  Adding users automatically is only done through the "configX" usage. If not using a "configX" then the files will be placed in the image and when users are added manually they will be placed in the user's home folder.  The operating system is in charge of setting the owner of these files.

* user names

Valid user names are the names included in the "rpdio-configX.sh" config file.  When a user is created, the script checks the "template" folder for a user by the same name.  If it exists, then the contents is copied to the newly created user folder.  These files will have the owner changed to the user.

* binary

Binary directories are "etc", "bin", "sbin". A check for each of these is made and if it exists it is moved to the corresponding file system location.  These files owner will be root.

Let me know if these should be created with different permissions.

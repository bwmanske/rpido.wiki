Command line Switches:

` -c #     use config #=1..9  0-show descriptions from config files`

` -w       write raspian to sdcard (default)`

` -i       image file operations`

 '-h name  sets /etc/hostname`

 -H #     #=2..9  number of sdcard images with hostname numbered

 -u ver   Rasbian version valid options "full", "normal" (default), "lite"

 -s       start shell on raspian - "exit" to close the shell

 -t       copy directory "template/" to sdcard or image

 -v       verbose - shell debug mode

` -q       quiet`

Usage examples:

./rpido.sh -i -h rpi3test -c 1 -s

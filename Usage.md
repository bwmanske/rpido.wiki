### Command line Switches:

<table>
  <tr>
    <td>-c</td>
    <td>#</td>
    <td>config # 1..9-Use the files in the rpido/config# directory.<br>config # 0-show descriptions from config files that exist.<br>- If the config does not exist - a template will be created and the script will exit.</td>
  </tr>
  <tr>
    <td>-w</td>
    <td></td>
    <td>Write Raspian to sdcard (default).</td>
  </tr>
  <tr>
    <td>-i</td>
    <td></td>
    <td>Image file operations.<br>- If config # was specified image(s) in created in the rpido/config# directory.<br>- No config causes the image to be created in the rpido directory.</td>
  </tr>
  <tr>
    <td>-h</td>
    <td>name</td>
    <td>The file /etc/hostname is set to the specified name</td>
  </tr>
  <tr>
    <td>-H</td>
    <td>#</td>
    <td>#=2..9 number of sdcard images - hostname + number suffix.<br>- Only valid with '-i' image option.<br>- Only valid with '-h name' option<br></td>
  </tr>
  <tr>
    <td>-u</td>
    <td>ver</td>
    <td>Rasbian version valid options "full", "normal" (default), "lite".<br>- Is able to override the config setting.</td>
  </tr>
  <tr>
    <td>-s</td>
    <td></td>
    <td>Start a chroot shell on Raspian using the arm emulator.<br>- If config # was specified this will run following the config operations.<br>- Only valid with '-i' image option.<br>- Type "exit" to close the shell.</td>
  </tr>
  <tr>
    <td>-t</td>
    <td></td>
    <td>Copy directory "template/" to sdcard or image<br>- Not Implemented - needed to get "add user" working first.<br>- This option may be moved to the config files</td>
  </tr>
  <tr>
    <td>-v</td>
    <td></td>
    <td>verbose mode - shell debug mode - maximum console output.</td>
  </tr>
  <tr>
    <td>-q</td>
    <td></td>
    <td>Quiet mode - minimum console output.</td>
  </tr>
</table>

### Usage examples:

`./rpido.sh`

Running the script with no parameters will check for the "normal" (not "full" and not "lite") and download it if necessary and write it to an SD card. Downloads are placed into the `rpido/DIST` directory, so if the latest zip file already exists in that directory the download will be skipped.

`./rpido.sh -u full`

Using the -u parameter allows the selection of the 3 image sizes.  Here "full" makes the script look for the Raspbian Full image for download and it will be written to the SD card.  Using "lite" causes the Raspbian lite image to be downloaded.  "normal" is the default.  This selection can be made in the config files, however the command line option will override the config file.

`./rpido.sh -h testsrvr`

Using the -h parameter will take the value "testsrvr" and place it in `/etc/hostname` effectively renaming your Raspberry PI to "testsrvr" when looking for it on your network.  The "normal" image will be used and it will be written to the SD card.

`./rpido.sh -i`

Using -i parameter will download the latest "normal" image if necessary.  It will be written to an image file by the same name in the `rpido` directory.

`./rpido.sh -i -c 1`

In this case, the normal image file operations are written. If the `rpido/config1` doesn't exist or the `rpido-config1.sh` file doesn't exist then the directory will be created and a sample config file properly named and made executable. If 

`./rpido.sh -i -h rpi3test -c 1 -s`

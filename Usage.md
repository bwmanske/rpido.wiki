Command line Switches:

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
    <td>#=2..9 number of sdcard images - hostname + number suffix.<br>- Only valid with -i image operation.<br></td>
  </tr>
  <tr>
    <td>-u</td>
    <td>ver</td>
    <td>Rasbian version valid options "full", "normal" (default), "lite".<br>- Is able to override the config setting.</td>
  </tr>
  <tr>
    <td>-s</td>
    <td></td>
    <td>Start a chroot shell on Raspian using the arm emulator.<br>- If config # was specified this will run following the config operations.<br>- Only valid with -i image operation.<br>- Type "exit" to close the shell.</td>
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

Usage examples:

`./rpido.sh -i -h rpi3test -c 1 -s`

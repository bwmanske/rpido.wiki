## Config Files

The config file below was created using:

'./rpido.sh -i -c 2'

Before this command ran the `rpido/config2` did not exist. Running the command created the directory and the file `rpido-config2.sh` then the file was made executable.

### Example Config File

    #!/bin/bash
    
    # add the settings here
    read_config_settings() {
        # URL for the Rasbian Image Download - uncomment one
        #CurlAddr=://downloads.raspberrypi.org/raspbian_full_latest    # link to Raspbian Full link (largest download)
        #CurlAddr=://downloads.raspberrypi.org/raspbian_latest         # link to Raspbian link
        #CurlAddr=://downloads.raspberrypi.org/raspbian_lite_latest    # Link to Raspbian Lite link (smallest download)
    
        # Target hardware settings - E=enable D=disable N=don't change
        Target_VNC_enable="N"
        Target_SPI_enable="N"
        Target_I2C_enable="N"
        Target_Serial_enable="N"
        Target_boot_config_enable="N"
    
        # VNC options when enabled
        Target_VNC_VncAuth="T"                  # T=true  F=false
        Target_VNC_password="abcd1234"
    
        # Country and time settings
        Target_2char_country_code="us"
        Target_timezone="America/Chicago"       # /etc/timezone
        Target_keyboard="pc105"                 # /etc/default/keyboard
        Target_kblayout=""
    
        # wpa ssid and password
        Target_wpa_ssid="ssid"                  # /etc/wpa_supplicant/wpa_supplicant.conf
        Target_wpa_password="password"
    
        # user to add - set password - salt - sudoers
        # Password create Ypwd=create password  Npwd=No password
        #      if created, password will be user name + salt (a string use quotes for numbers)
        #      reserved salt values
        #        - "(ns)" represents a blank value
        #        - "Ysudo" and "Nsudo" will cause the script to think salt is blank
        # sudoers - Ysudo=add to sudoers  Nsudo=don't add
        #      You must have a password to be added to list
        Target_New_Users+=(adam  Ypwd "1234" Ysudo)
        Target_New_Users+=(bill  Npwd "(ns)" Nsudo)
        Target_New_Users+=(chris Ypwd onion  Ysudo)
        Target_New_Users+=(deb   Ypwd "(ns)" Ysudo)
    }
    
    # main part of the file use for file description
    echo -e "----------------------------------------"
    echo -e "This config file is the template.\n"
    echo -e "Additional Details:"
    echo -e "You Need to:"
    echo -e " - put you config description here"
    echo -e " - uncomment the CurlAddr for one of the Raspbian distros."
    echo -e " - set the 2 char country code"
    echo -e " - uncomment a timezone"
    echo -e " - set wpa ssid and password"
    echo -e " - set new users to add"
    echo -e "\n   ...   more to come   ..."
    echo -e "----------------------------------------"

I have attempted to include all options here with instructions. 

The VNC target hardware setting is for RealVNC. `Target_VNC_VncAuth=N` makes RealVNC use it's native authorization.  A 'Y' will use VNC authentication which is compatible with other VNC clients.  I have tested it with TightVNC.

All other target hardware settings have no effect.
Get the latest Raspbian and copy it to the SD card.

Mount the root partition (Ian fill this in with proper instructions) and run the following commands as root:

    mkdir $MOUNTPOINT/home/pi/.ssh
    curl https://github.com/$USERNAME.keys >> $MOUNTPOINT/home/pi/.ssh/authorized_keys
    chmod 0700 $MOUNTPOINT/home/pi/.ssh
    chmod 0600 $MOUNTPOINT/home/pi/.ssh/authorized_keys
    chown -R 1000:1000 $MOUNTPOINT/home/pi/.ssh
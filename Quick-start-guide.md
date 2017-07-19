This quick start guide assumes that you are starting with a freshly installed Linux machine (in the illustration below, an Ubuntu 16.04LTS machine is used).

1. Clone the repository

    `git clone http://github.com/amrith/rpi-image-builder`

2. Install prerequisite packages

    `sudo git update`
    `sudo apt-get install -y qemu-user-static debootstrap curl kpartx`

3. Install pip

    `wget https://bootstrap.pypa.io/get-pip.py`
    `sudo python get-pip.py`

4. Install disk-image-builder

    `git clone http://git.openstack.org/openstack/diskimage-builder`
    `cd diskimage-builder`
    `sudo python ./setup.py install`
    `sudo pip install -r requirements.txt`

5. Choose the elements you want in your image and build it

The quickest way to do this is to consult the build.bash script provided in [rpi-image-builder/tools](https://github.com/amrith/rpi-image-builder/blob/master/tools/build.bash), update the WiFi information for the location where you'll be using the Raspberry Pi, and running it.

    `build.bash`

This script builds a Debian based, and a Raspbian based image and it takes about 24 minutes on my machine (about 12 for each).

6. Install your image and boot

The build.bash script contains a command which will produce a Debian based image and a Raspbian based image; you can edit it to build just one or the other at your discretion. To install the image on a MicroSD card, you simply do this:

    `sudo dd if=./debian.raw of=<PATH TO MICROSD CARD> bs=4M`

For example, on my machine, the MicroSD card is /dev/sdc so I execute

    `sudo dd if=./debian.raw of=/dev/sdc bs=4M`
    `sudo eject /dev/sdc`

7. Local (console) access

Pull the MicroSD card out, put it in the Raspberry Pi and you will be able to login from the console using:

Username: <same as the user who build the image>
Password: <same as the username>

8. Remote access

Your public key (from ~/.ssh/id_rsa.pub) would have been placed as an authorized key into the user account created for you. You will therefore be able to ssh into the instance:

    `ssh 10.40.91.15`
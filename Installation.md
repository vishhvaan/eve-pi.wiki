The software was tested on the Raspbian Buster operating system
installed on a Raspberry Pi model 3B. The software instructions are
written for this combination of software. However, these instructions
should also work on any Debian-based operating system installed on
versions of the Raspberry Pi 3 or 4. To maintain ease of use, the
software installer can be run on an empty installation of Raspbian which
will download and setup all software requirements. It will also ensure
that the web interface launches every time the Raspberry Pi is
restarted. Alternatively, a Docker image compiled on the ARM
architecture is available on the GitHub repo. This image and associated
Dockerfile will streamline the installation process and also allow for
deployment across many ARM devices. The instructions below detail the
set-up process with the installer from the GitHub.

Steps to install the software on the Raspberry Pi are as follows:

1.  Download and flash the Raspbian Buster OS on an SD card.

2.  Insert the SD Card into the Pi and connect the Pi to a display,
    keyboard, and the local area network.

3.  Note the IP address of the device with the command `ifconfig`.

4.  Enter super user mode with the command: `sudo su`.

5.  Run the setup script by entering the command: `bash <(curl -s
    https://raw.githubusercontent.com/vishhvaan/eve-pi/master/st_eve.sh)`

6.  Follow the on-screen instructions to install the software.

7.  If the Pi has a browser, navigate to the web interface by accessing:
    <http://localhost>.

8.  On a browser on the network, navigate to the web interface by
    accessing the IP address or hostname of the device (e.g.:
    <http://eve.local_domain.net>).

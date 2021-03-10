## Install Raspberry Pi OS (previously Raspbian) on your RPi

There are a number of operating systems to chose from on the [official RPi download page](https://www.raspberrypi.org/downloads/) on [www.raspberrypi.org](http://www.raspberrypi.org). We want to work with the official distribution *Raspberry Pi OS* (previously Raspbian). 

I ran my setup headless (without a screen and keyboard) and connecting to the Raspberry Pi via ssh. To do that, these are these steps I followed.

Setting up the Phoniebox via a SSH connection saves the need for a monitor and a mouse. The following worked on Raspberry Pi OS (previously Raspbian) Stretch and Buster.

- Download the Raspberry Pi OS Lite image
- Flash your SD card with the Raspberry Pi OS image following this guide
- Eject the card and insert it again. This should get the boot partition mounted.
- In the boot partition, create a new empty file called ssh (no file extension). This will enable the SSH server later.
- Create another file in the same place called wpa_supplicant.conf. Set the file content according to the following example:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE
network={
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
}
```

Replace DE with your 2-letter ISO code for your country The mentioned ISO code is DE for Germany, US for USA...

Note: This works for WPA-secured wifi networks, which should be the vast majority.

- Save the file
- Unmount and eject the card, insert it into the Raspy, boot.
- Find out the IP address of the raspberry. Most Wifi routers have a user interface that lists all devices in the network with the IP address they got assigned.
- Connect via ssh with username pi and password raspberry.




## Install Phoniebox for Buster (one line script)

The script asks you, if you want Spotify enabled or not (Get your Spotify API credentials from https://mopidy.com/ext/spotify/ you will need them for the install). There is only one script now. Copy it into your terminal.
I have changed the address of the repo to point to this repo.

~~~
cd; rm buster-install-*; wget https://raw.githubusercontent.com/jorgemiar/RPi-Jukebox-RFID/master/scripts/installscripts/buster-install-default.sh; chmod +x buster-install-default.sh; ./buster-install-default.sh
~~~

Having said this, you might learn a bit more about your Raspberry Pi to walk through the installation process step by step, like this:

The one line install command contains five separate commands linked up by replacing the *end of line* with `;`. The commands do the following:

* `cd` - move to the home directory
* `rm buster-install-*` - remove previously downloaded versions of the install script
* `wget https://raw.githubusercont...` - download the actual install script from github
* `chmod +x Buster-install-default.sh` - make the script executable
* `./buster-install-default.sh` - run the script

### Set a static IP address for your RPi

If you haven't done it already through SSH or using the prompts from the install script, you should set up a static IP address. To be able to log into your RPi over SSH from any machine in the network every time it boots up, you need to give your machine a static IP address.

Check if the DHCP client daemon (DHCPCD) is active.
~~~~
sudo service dhcpcd status
~~~~
If you don't get any status, you should start the `dhcpcd` daemon:
~~~~
sudo service dhcpcd start
sudo systemctl enable dhcpcd
~~~~
Check the IP address the RPi is running on at the moment:
~~~~
$ ifconfig

wlan0     Link encap:Ethernet  HWaddr 74:da:38:28:72:72  
          inet addr:192.168.178.82  Bcast:192.168.178.255  Mask:255.255.255.0
          ...
~~~~
You can see that the IP address is 192.168.178.82. We want to assign a static address 192.168.178.199.

**Note:** assigning a static address can create conflict with other devices on the same network which might get the same address assigned. Therefore, if you can, check your router configuration and see if you can assign a range of IP addresses for static use.

Change the IPv4 configuration inside the file `/etc/dhcpcd.conf`.
~~~~
sudo nano /etc/dhcpcd.conf
~~~~
Don't be surprised, if the file is empty. Then only add the lines below. In my case, I added the following lines to assign the static IP. You need to adjust this to your network needs:

~~~~
interface wlan0
static ip_address=192.168.178.199
static routers=192.168.178.1
static domain_name_servers=192.168.178.1
~~~~
Save the changes with `Ctrl & O` then `Enter` then `Ctrl & X`.

## Wiring & Configuration

### WM8960 Sound Card
#### Wiring

#### Config

### PN532 RFID/NFC Reader Config
#### Wiring

#### Config



### GPIO Buttons & Rotary Encoder
#### Wiring

#### Config

## The Phoniebox Web App
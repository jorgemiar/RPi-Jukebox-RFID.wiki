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

Plug the unit into the GPIO Pins.

The soundcard will use the following pins:

```
GPIO	Pin	WM8960 Hi-Fi Sound Card
2	3	I2C_SDA P_SDA
3	5	I2C_SCL P_SCL
18	12	I2S_CLK P18
19	35	I2S_LRCLK P19
20	38	I2S_ADC
21	40	I2S_DAC
```
This sound card provides a male gpio header so you can connect jumper wires as it if was the normal raspberry pi gpio header. When connecting multiple buttons, make sure you don't use GPIO pins which are already in use by the soundcard.

The only additional wiring will be the speakers to the speaker terminals.

#### Config

Install the waveshare audio HAT driver:

```
git clone https://github.com/waveshare/WM8960-Audio-HAT
cd WM8960-Audio-HAT
sudo ./install.sh 
sudo reboot
```

Inside the root /etc/ folder (`cd /etc`), edit the audio_output field in mpd.conf (`sudo nano mpd.conf`) so that it has the following:

```
audio_output {
        type            "alsa"
        name            "WM8960 HiFi HAT"
        device          "hw:CARD=wm8960soundcard,DEV=0" # optional
        mixer_type      "hardware"      # optional
        mixer_device    "hw:CARD=wm8960soundcard"       # optional
        mixer_control   "Master"                # optional
        mixer_index     "0"             # optional
}
```

Inside the RPi-Jukebox-RFID settings folder, make sure `AudioiFaceName` is set to Master inside the global.conf and AudioiFaceName files. The VolumeManager should be mpd inside global.conf .


### PN532 RFID/NFC Reader Config
#### Wiring

It has been tested with the I2C interface. Using SPI might work as well, but it has not been tested.

Connect the PN532 RFID reader to the GPIO pins

    | PN532 | Raspberry Pi | Raspi Pins |
    | ----- | ------------ | ---------- |
    | 5V    | 5V           |     4      |
    | GND   | GND          |     6      |
    | SDA   | GPIO 2 (SDA) |     3      |
    | SCL   | GPIO 3 (SCL) |     5      |


#### Config

Go to RPi-Jukebox-RFID/components/rfid-reader/PN532/

Run the `setup_pn532.sh` script (recommended) or follow the manual steps:

1. Activate the I2C interface of the Raspberry Pi
    - `sudo raspi-config`
    - Select "5 Interfacing Options" -> I2C -> yes
    - or instead of using the UI, here is the CLI command:
        `sudo raspi-config nonint do_i2c 0`

2. Install I2C tools
    - `sudo apt-get install i2c-tools`

3. Check that the reader is found trough I2C
    - check `sudo i2cdetect -y 1`
    - output should look like this:


                 0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
            00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
            10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
            20: -- -- -- -- 24 -- -- -- -- -- -- -- -- -- -- -- 
            30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
            40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
            50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
            60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
            70: -- -- -- -- -- -- -- -- 

    - if the table is empty, try switching I2C off and on again in raspi-config or reboot

4. Configure experimental reader
   - `cd scripts`
   - `cp Reader.py.experimental Reader.py`
   - Run `python3 RegisterDevice.py`
   - Select 2 (PN532)

5. Restart the phoniebox-rfid-reader service
   - `sudo systemctl restart phoniebox-rfid-reader.service`



### GPIO Buttons & Rotary Encoder
#### Wiring

#### Config

## The Phoniebox Web App
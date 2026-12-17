# Mothbox Firmware

## Contents

- [Get the ready-made firmware](#get-the-ready-made-firmware)
- [Build the firmware from scratch](#build-the-firmware-from-scratch)
  - [Choose STANDARD or LITE version](#choose-standard-or-lite-version)
  - [Flash Raspberry Pi OS onto a microSD card](#flash-raspberry-pi-os-onto-a-microsd-card)
  - [Open a terminal on the Mothbox](#open-terminal-on-the-mothbox)
  - [Set up the OS](#set-up-the-os)
    - [Install the latest updates](#install-the-latest-updates)
    - [Install additional software [LITE only]](#install-additional-software-lite-only)
    - [Enable VNC [STANDARD only]](#enable-vnc-standard-only)
    - [Enable rclone](#enable-rclone)
    - [Enable passwordless sudo](#enable-passwordless-sudo)
    - [Fix USB automounting](#fix-usb-automounting)
    - [Set up WiFi hotspot](#set-up-wifi-hotspot)
    - [Reboot](#reboot)
  - [Install the Mothbox scripts and startup files](#install-the-mothbox-scripts-and-startup-files)
  - [Run the setup script](#run-the-setup-script)
  - [Set up cron](#set-up-cron)
  - [Customise your Mothbox settings](#customise-your-mothbox-settings)
  - [Keep it updated](#keep-it-updated)
- [Changelog](#changelog)

## Get the ready-made firmware

The ready-made firmware can be downloaded from [here](https://drive.google.com/drive/folders/1o3aGB1MZUrNxRoGycFVw_ofUQehrjuqF). You'll usually want to use the latest version of the "Mothbox_Unified" firmware. Instructions for installing it to a microSD card and configuring it are [here](https://mothbox.org/docs/usage/initialsetup/).

## Build the firmware from scratch

The following instructions describe how to build a Mothbox image from scratch. Why would you want to do this? Well, there are several reasons:

- **To learn how it all works.** Understanding how the Mothbox software all fits together can help you troubleshoot when things go wrong.

- **To make it easier to keep Mothbox updated.** The standard method to get new features and updates for Mothbox is to download a full new image onto the microSD card. This wipes all your settings and customisations, so you have to reconfigure the new image. The section [Keep it updated](#keep-it-updated) describes how to keep the software up to date without needing to overwrite the microSD card and lose your settings.

- **So that you can use the latest Raspberry Pi OS.** The current Mothbox firmware (6.1.5) is based on Raspberry Pi OS "Bookworm", which is now classified as "legacy" software. The latest version of Raspberry Pi OS "Trixie" includes security fixes and enhancements that you might want, especially if you are running your Mothbox connected to the Internet.

- **To make a "Lite" version of the firmware.** The current Mothbox firmware (6.1.5) is based on the full desktop version of Raspberry Pi OS. If you are only going to run a Mothbox for data collection in the field, there is no need for it to start up a full desktop each time it boots. Raspberry Pi OS is also available in a slimmed-down "Lite" version with minimal pre-installed software and no desktop. Building Mothbox on Raspberry Pi OS Lite could create a smaller image, with faster load times and lower memory usage.

### Choose STANDARD or LITE version

In the instructions below, choose which version of the firmware you want to build: 

- **STANDARD** - This is equivalent to the standard Mothbox firmware.
  - **include** steps marked [STANDARD only]
  - _ignore_ steps marked [LITE only]
- **LITE** - A slimmed down firmware without desktop support.
  - **Include** steps marked [LITE only]
  - _Ignore_ steps marked [STANDARD only] 

### Flash Raspberry Pi OS onto a microSD card

You need to start with a freshly installed copy of Raspberry Pi OS on a microSD card. The following steps describe in detail how to do this. Some parts of the Mothbox software rely on the OS being set up in a particular way, so only change the settings below if you know what you are doing!

- Insert a blank or reusable microSD card into your computer

- Download, install and run [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

- For _Device_ choose **Raspberry Pi 5**, then click **NEXT**
  
<details>
<summary>_Device_ screenshot</summary>
![Select the device](./img/imager-step-01-device.png)
</details>

- For _OS_:

  **EITHER:**

  - choose **Raspberry Pi OS (64-bit)** [STANDARD only]
<details>
<summary>_OS_ STANDARD screenshot</summary>
![Select standard operating system](./img/imager-step-02-os-std.png)
</details>

  **OR:**

  - choose **Raspberry Pi OS (other)** followed by **Raspberry Pi OS Lite (64-bit)** [LITE only]

<details>
<summary>_OS_ LITE screenshots</summary>
![Select operating system](./img/imager-step-02-os-lite-a.png)
![Select operating system](./img/imager-step-02-os-lite-b.png)
</details>

  Then click **NEXT**

- For _Storage_ select the microSD card you inserted earlier, then click **NEXT**

<details>
<summary>_Storage_ screenshot</summary>
![Select storage](./img/imager-step-03.png)
</details>

- For _Customisation: Hostname_, enter **mothbox** then click **NEXT**

<details>
<summary>_Customisation: Hostname_ screenshot</summary>
![enter a hostname](./img/imager-step-04a-hostname.png) 
</details>

- For _Customisation: Localisation_, choose your locale, time zone and keyboard layout, then click **NEXT**

<details>
<summary>_Customisation: Locale_ screenshot</summary>
![Choose your locale settings](./img/imager-step-04b-localisation.png)
</details>

- For _Customisation: User_, enter **pi** for the username, and either the default Mothbox password, **luna** or your own password.
  
> [!IMPORTANT]
> **Do not enter a different username here** - the Mothbox scripts currently rely on running as the **pi** user. If you choose a different password, make sure that you remember it or you will lose access to your Mothbox

<details>
<summary>_Customisation: User_ screenshot</summary>
![Enter a username and password](./img/imager-step-04c-user.png) 
</details>

- For _Customisation: WiFi_ enter your own WiFi network name (SSID) and password (key) then click **NEXT**. You can also leave these fields blank and configure networking on the Mothbox later on using its own hotspot access

<details>
<summary>_Customisation: WiFi_ screenshot</summary>
![Enter WiFi details](./img/imager-step-04d-wifi.png)
</details>

- For _Customisation: Remote access_, **enable ssh**, and **use password authentication** and click **NEXT**

<details>
<summary>_Customisation: Remote access_ screenshot</summary>
![Enable SSH](./img/imager-step-04e-ssh.png)
</details>

- For _Customisation: Raspberry Pi Connect_, leave this **disabled** and click **NEXT**. We'll install VNC separately later

<details>
<summary>_Customisation: Raspberry Pi Connect_ screenshot</summary>
![Leave Raspberry Pi Connect disabled](./img/imager-step-04f-connect.png)
</details>

- Check the summary page and then click **WRITE**

<details>
<summary>_Summary_ screenshot</summary>
![Summary](./img/imager-step-04h-summary-full.png)
</details>

- Pay attention to the warning dialog, and if you are happy with everything wait a few seconds then go ahead and click **I UNDERSTAND, ERASE AND WRITE**

<details>
<summary>_Warning_ screenshot</summary>
![Warning](./img/imager-step-05-warning.png)
</details>

- Wait for the image to be written to the microSD card and verified ...

<details>
<summary>_Writing the image_ screenshot</summary>
![Writing the image](./img/imager-step-06-writing.png)
</details>

- ... then click **FINISH**. Once Raspberry Pi Imager has closed, eject the microSD card from your computer 

<details>
<summary>_Finished_ screenshot</summary>
![Finished](./img/imager-step-07-finish.png)
</details>

### Open a terminal on the Mothbox

Put the microSD card you've just created into the Raspberry Pi of the Mothbox. You can connect a monitor and keyboard to the Raspberry Pi, or, if you've configured your own WiFi network in the above steps correctly you should be able to connect to it remotely from another computer over WiFi.

Supply power to the Mothbox and wait for the Raspberry Pi to start up.

Open a terminal prompt:

**Directly on the Mothbox**

- Type CTR-ALT-T

**From a Windows computer**: 

- Click the Start button or hit the Windows key, then type "cmd" followed by ENTER to open a command window
- Enter `ssh pi@mothbox.local` 
- Enter the password (default=`luna`)

**From a Mac computer:**

- Type CMD-SPACE to open Spotlight, then type "terminal" followed by ENTER to open a terminal window
- Enter `ssh pi@mothbox.local`
- Enter the password (default=`luna`)

**From a Linux computer:**

- Type CTRL-ALT-T
- Enter `ssh pi@mothbox.local`
- Enter the password (default=`luna`)

If you're connecting from another computer and SSH asks if you're sure you'd like to connect, reply "yes".

> [!TIP]
>
> The remaining steps require entering commands into the terminal window. Rather than typing the commands out by hand, you can copy and paste them from this document. When pasting text into the terminal window, the normal keyboard shortcut (CTRL-C) won't work. You may need to use a different keyboard shortcut (for example, in Linux you need to use CTRL-SHIFT-C) or use the right-click menu with the mouse.
>

Copy and paste the following command into the terminal window to check that the Mothbox can see the Internet:

```shell
ping -c3 example.com
```

When you've pasted the command, check that it has been copied across correctly. You can edit the command using the keyboard if necessary, and then hit ENTER to run it. The output of the command should look something like this:

```text
PING example.com (104.20.23.154) 56(84) bytes of data.
64 bytes from 104.20.23.154: icmp_seq=1 ttl=55 time=31.1 ms
64 bytes from 104.20.23.154: icmp_seq=2 ttl=55 time=24.5 ms
64 bytes from 104.20.23.154: icmp_seq=3 ttl=55 time=22.4 ms

--- example.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 22.403/25.995/31.107/3.712 ms
```
All of the remaining steps require Internet access, so if you get 100% packet loss, or "host not found", check your network settings before continuing!

### Set up the OS

#### Install the latest updates

Raspberry Pi Imager should have installed a version of Raspberry Pi OS that includes all of the latest updates, but it doesn't hurt to check:

```shell
sudo apt update && sudo apt upgrade
```

#### Install additional software [LITE only]

If you are using the Raspberry Pi OS Lite, install additional software:

```shell
sudo apt install git python3-pil libfribidi0 libraqm0 python3-piexif python3-numpy python3-psutil python3-smbus2 python3-picamera2
```

#### Enable VNC [STANDARD only]

Enable VNC if you have installed standard Raspberry Pi OS, so that you can use TigerVNC from another computer to access the GUI desktop on the Mothbox:

```shell
sudo raspi-config nonint do_vnc 0
```

#### Enable rclone

Rclone is a new Mothbox feature that allows upload of photos and logs to Internet cloud servers. If you want to enable it, install rclone:

```shell
sudo apt install rclone
```

#### Enable passwordless sudo

Newer versions of Raspberry Pi OS ask you to reenter your password frequently when you use the `sudo` command. If you find it irritating, and are comfortable with the slightly reduced security, you can enable passwordless sudo for the _pi_ user:

```shell
echo 'pi ALL=(ALL:ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/010_pi-nopasswd
```

#### Fix USB automounting

Newer versions of Raspberry Pi OS automatically mount USB memory sticks at `/media/pi/<volume>`, while Mothbox expects them to appear at `/media/<volume>` , stopping the backup of photos and logs. Here is the fix:  

```shell
echo 'ACTION=="add", SUBSYSTEMS=="usb", SUBSYSTEM=="block", ENV{ID_FS_USAGE}=="filesystem", RUN{program}+="/usr/bin/systemd-mount --no-block --collect $devnode /media/%k"' | sudo tee /etc/udev/rules.d/99-usb-mount.rules
```

#### Set up WiFi hotspot

The Mothbox can automatically create a WiFi hotspot that you can connect to if there aren't any known WiFi networks nearby. It uses [AccessPopup](https://github.com/RaspberryConnect/AccessPopup) by Graeme Richards of [RaspberryConnect.com](https://raspberryconnect.com)

- Download the current version of the _AccessPopup_ software:

  ```shell
  git clone https://github.com/RaspberryConnect/AccessPopup.git /home/pi/AccessPopup
  ```

- Change to the AccessPopup directory:

  ```shell
  cd /home/pi/AccessPopup
  ```

- The AccessPopup installer has recently changed the location where AccessPopup should be installed, which confuses some of the Mothbox scripts. Patch the installer so that it uses the original location:

  ```shell
  sed -i 's|script_path="/usr/local/bin/"|script_path="/usr/bin/"|' installconfig.sh
  ```

- Run the installer:

  ```shell
  sudo bash ./installconfig.sh
  ```

- Choose option **1 = Install AccessPopup Script** and wait for the software to be installed, then press a key to return to the main menu

- Choose option **2 = Change the AccessPopup SSID or Password**

- Enter `mothboxwifi` as the new SSID

- Enter `lunaluna` as the new password

- Check that the new settings are correct, then press a key to return to the main menu

- Choose option **9 = Exit**

#### Reboot

After making the above changes, you will need to reboot the Mothbox before they come into effect. You can either do that now, or wait until after installing the Mothbox scripts and startup files:

```shell
sudo reboot
```

> [!WARNING]
> If you are connecting from another computer, rebooting will drop your connection! You will have to wait until the Raspberry Pi starts up again and then reconnect using SSH.

### Install the Mothbox scripts and startup files

Download the current version of the Mothbox software repository:

```shell
git clone https://github.com/Digital-Naturalism-Laboratories/Mothbox_Firmware.git /home/pi/Mothbox_Firmware
```

Create a _Desktop_ folder if installing on Raspberry Pi OS Lite [LITE only]:

```shell
mkdir /home/pi/Desktop
```

Copy the scripts to the Mothbox folder on the Desktop

```shell
rsync -av /home/pi/Mothbox_Firmware/Mothbox_Unified/ /home/pi/Desktop/Mothbox/
```

Install the Mothbox desktop wallpaper [STANDARD only]:

```shell
pcmanfm --set-wallpaper /home/pi/Desktop/Mothbox/graphics/desktop.png
```

Copy the startup files to the boot partition:

```shell
sudo rsync -av -O --no-perms --no-owner --no-group /home/pi/Mothbox_Firmware/mothbox_custom_Unified/ /boot/firmware/mothbox_custom/
```

Copy the Mothbox startup config file over the default Raspberry Pi OS version:

```shell 
sudo cp /boot/firmware/mothbox_custom/reference_boot_config.txt /boot/firmware/config.txt
```

Reboot the Mothbox:

```shell
sudo reboot
```

### Run the setup script

The Mothbox files include a handy script which checks that all the necessary software and settings are present and warns you about any problems:

```shell
bash /home/pi/Desktop/Mothbox/scripts/setup_new_image.sh
```

If all is well, the output should look something like this:

```text
=== 1. config.txt ===
  OK   config.txt already matches the reference

=== 2. Bootloader EEPROM (RTC wake depends on this) ===
  OK   POWER_OFF_ON_HALT=1
  OK   WAKE_ON_GPIO=0
       bootloader: 2025/12/08 19:29:54

=== 3. Hardware interfaces ===
  OK   /dev/i2c-1 (sensors, config switches)
  OK   /dev/spidev0.0 (e-paper display)
[mothbox_hw] could not write /var/lib/mothbox/state/hardware.txt: [Errno 13] Permission denied: '/var/lib/mothbox'
  OK   DS18B20 board thermometer (28-03254263eab4)
  OK   camera: 0 : ov64a40 [9248x6944 10-bit] (/base/axi/pcie@1000120000/rp

=== 4. Software the firmware depends on ===
  OK   Pillow FreeType (display fonts)
  OK   python modules (piexif, numpy, psutil, smbus2)
  OK   rclone v1.60.1-DEV (cloud upload)
  OK   scripts are executable

=== 5. Which Mothbox does the firmware think this is? ===
       [mothbox_hw] hardware=pro (i2c:expanders@0x20,0x21,0x22+ltr-303+ina219) i2c=['0x20', '0x21', '0x22', '0x29', '0x40'] voltage_sensor=ina219 light_sensor=ltr-303 settle=0.2s
       {
        "hardware": "pro",
        "detected_by": "i2c:expanders@0x20,0x21,0x22+ltr-303+ina219",
        "i2c_found": [
         32,
         33,
         34,
         41,
         64
        ],
        "voltage_sensor": "ina219",
        "light_sensor": "ltr-303",
        "settle_s": 0.2,
        "detected_at": "2026-12-12T15:30:23"
       }

=== Result ===
  Box looks good. Next: the 2-minute wake test --
    echo 0 | sudo tee /sys/class/rtc/rtc0/wakealarm >/dev/null
    echo +120 | sudo tee /sys/class/rtc/rtc0/wakealarm >/dev/null
    cat /sys/class/rtc/rtc0/wakealarm && sudo shutdown -h now

```

If there are problems, the script should tell you what to do.

### Set up cron

The Mothbox has to run scripts at certain times, and this is done using a system service call _cron_, which stores its settings in a special file call a _crontab_. The syntax that _crontab_ uses is strange and fussy, so be particularly careful when copying and pasting the following commands!

>  [!IMPORTANT]
>
> **Don't attempt to change any schedule settings using _cron_**. The scripts are designed to be run regularly and will check if there's anything they need to do on each run from the settings you configure in _mothbox_settings.csv_

- Set the main scheduler to run every time the Mothbox starts:

  ```shell
  (sudo crontab -l 2>/dev/null; echo "@reboot /usr/bin/python3 -u /home/pi/Desktop/Mothbox/Scheduler.py >> /home/pi/Desktop/Mothbox/logs/Scheduler_log.txt 2>&1") |sudo crontab -
  ```

- Set the backup script to run every minute:

  ```shell
  (sudo crontab -l 2>/dev/null; echo "*/1 * * * * cd /home/pi/Desktop/Mothbox && python3 Backup_Files.py >> /home/pi/Desktop/Mothbox/logs/Backup_log.txt 2>&1") | sudo crontab -
  ```

- Set the attractor script to run every minute:

  ```shell
  (sudo crontab -l 2>/dev/null; echo "*/1 * * * * cd /home/pi/Desktop/Mothbox && python3 Attract_On.py >> /home/pi/Desktop/Mothbox/logs/Attract_On_log.txt 2>&1") | sudo crontab -
  ```

- Set the takephoto script to run every minute:

  ```shell
  (sudo crontab -l 2>/dev/null; echo "*/1 * * * * /home/pi/Desktop/Mothbox/TakePhoto.py >> /home/pi/Desktop/Mothbox/logs/TakePhoto_log.txt 2>&1") | sudo crontab -
  ```

- Set the WiFi hotspot to check its status every minute:

  ```shell
  (sudo crontab -l 2>/dev/null; echo "*/1 * * * * sudo /usr/bin/accesspopup >/dev/null 2>&1") | sudo crontab -
  ```
  
- Set the diagnostics script to run every two minutes:

  ```shell
  (sudo crontab -l 2>/dev/null; echo "*/2 * * * * cd /home/pi/Desktop/Mothbox/ && python3 Diagnostics.py") | sudo crontab -
  ```

Once all those lines have been entered, you can check if they are correct by running:

```shell
sudo crontab -l
```

The output should look _exactly_ like this:

```text
@reboot /usr/bin/python3 -u /home/pi/Desktop/Mothbox/Scheduler.py >> /home/pi/Desktop/Mothbox/logs/Scheduler_log.txt 2>&1
*/1 * * * * cd /home/pi/Desktop/Mothbox && python3 Backup_Files.py >> /home/pi/Desktop/Mothbox/logs/Backup_log.txt 2>&1
*/1 * * * * cd /home/pi/Desktop/Mothbox && python3 Attract_On.py >> /home/pi/Desktop/Mothbox/logs/Attract_On_log.txt 2>&1
*/1 * * * * /home/pi/Desktop/Mothbox/TakePhoto.py >> /home/pi/Desktop/Mothbox/logs/TakePhoto_log.txt 2>&1
*/1 * * * * sudo /usr/bin/accesspopup >/dev/null 2>&1
*/2 * * * * cd /home/pi/Desktop/Mothbox/ && python3 Diagnostics.py
```

If you spot any problems, don't repeat any of the above steps! You can edit the settings (carefully) using the following command:

```shell
sudo crontab -e
```

### Customise your Mothbox settings

The Mothbox is now ready to run using the default settings. Before you run it, though, you will probably want to customise your _mothbox_seetings.csv_ file.

**EITHER:**

- Shut down the Mothbox (don't reboot it!):

  ```shell
  sudo shutdown now
  ```

- Remove the microSD card from the Mothbox, put it into your computer and edit the settings using the instructions [here](https://mothbox.org/docs/usage/initialsetup/#configure-mothbox)

> [!TIP]
>
> You can also take an image of the microSD card at this stage and copy it to other cards if you want to set up multiple Mothboxes. If you're doing that, you might also want to take a look at `/home/pi/Desktop/Mothbox/scripts/prepare_image.sh` to see what it does

- Put the microSD card back into the Mothbox and turn it on

**OR:**

- Edit the settings file directly on the Mothbox:

  ```shell
  sudo nano /boot/firmware/mothbox_custom/mothbox_settings.csv
  ```

  `nano` is a reasonably user-friendly text editor that you can use to edit the file. When you are happy with your changes, type CTRL-O to save the file and CTRL-X to exit

- Reboot

  ```shell
  sudo reboot
  ```

Your Mothbox should now be ready to use!

### Keep it updated

When new versions of Mothbox are released, you don't have to go through the whole installation again. You can just do the following:

- [Open a terminal on the Mothbox](#open-a-terminal-on-the-mothbox)

- Update the operating system and software:

  ```shell
  sudo apt update && sudo apt upgrade
  ```

- Change to the repository folder:

  ```shell
  cd /home/pi/Mothbox_Firmware
  ```

- Download the latest version of the repository

  ```shell 
  git pull
  ```

- Copy the updated scripts to the Mothbox folder on the Desktop

  ```shell
  rsync -av /home/pi/Mothbox_Firmware/Mothbox_Unified/ /home/pi/Desktop/Mothbox/
  ```

- Copy the updated startup files to the boot partition. **NOTE**: this is a slightly different command to when you ran it the first time. It doesn't overwrite your customised settings files.

  ```shell
  sudo rsync -av -O --no-perms --no-owner --no-group --exclude '._*' --exclude 'mothbox_settings.csv' --exclude 'camera_settings.csv' /home/pi/Mothbox_Firmware/mothbox_custom_Unified/ /boot/firmware/mothbox_custom/
  ```

- Run the Mothbox setup script and fix any problems:

  ```shell
  bash /home/pi/Desktop/Mothbox/scripts/setup_new_image.sh
  ```

- Reboot:

  ```shell
  sudo reboot
  ```

------

## Changelog

- 20261217 - Add STANDARD and LITE instructions
- 20261216 - Add USB automounting fix
- 20261216 - Minor edits. Add _accesspopup_ line to cron. 
- 20261213 - First version

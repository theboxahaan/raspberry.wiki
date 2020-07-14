
## Getting Started
This wiki basically captures my notes while fiddling around with the `Raspberry Pi 4B`. I will probably rewrite this many times over the course of getting something useful out of it, so bear with `(ಠ_ಠ)`

<table role="table">
<thead></thead>
<tbody>
<tr>
<td>The board in question is a <strong>Raspberry Pi 4 Model B 2GB RAM</strong><sup><a href="https://www.raspberrypi.org/products/raspberry-pi-4-model-b/" rel="nofollow">[1]</a></sup>. This time the board is equipped with a <code>BCM2711 Quad core Cortex-A72 (ARM v8) 64-bit SoC</code>And they have <em>very graciously</em> made some documentation available.<sup><a href="https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711/README.md" rel="nofollow">[2]</a></sup>. The <code>BCM2711</code> contains as mentioned, quad core <code>Cortex-A72 Arm V8</code> Based Soc as the processing unit with <code>64 bit</code> cores. For the GPU, we have a <strong>new</strong> <code>32 bit</code> <code>VideCore VI 3D</code>unit clocked at 500MHz, with no documentation available. 👏  Note that at the time of writing, Raspberry Pi OS does not officially have a 64 bit distribution.</td>
<td><img src="https://camo.githubusercontent.com/ba5c629e646674469c53957fdf1245fb0896beea/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f612f61392f527562655f476f6c6462657267253237735f25323253656c662d4f7065726174696e675f4e61706b696e2532325f25323863726f707065642532392e676966" width="428px" height="302px" data-canonical-src="https://upload.wikimedia.org/wikipedia/commons/a/a9/Rube_Goldberg%27s_%22Self-Operating_Napkin%22_%28cropped%29.gif"></td>
</tr>
</tbody>
</table>




## Installing The Raspbian Image <sup>[[3]](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)</sup>
I chose to go with the [`Raspberry Pi OS(32 bit) Lite`](https://www.raspberrypi.org/downloads/raspberry-pi-os/) based on `Debian Buster` at the time, because of its small size. Installing it onto a FAT32 formatted SD Card was fairly straightforward. 
```shellscript
dd bs=4M if=2020-02-13-raspios-buster.img of=/dev/<sdX> conv=fsync status=progress
```
This creates two partitions, namely, `boot` and `rootfs`. The latter contains distribution specific files and the root file system. `boot` is mounted as `\boot` once Linux has booted and is what I am mostly interested in.
The installation by default writes a multitude of files in the `boot` partition to support various Raspberry Pi models, the specifics of which  are are summarised in the official [docs](https://www.raspberrypi.org/documentation/configuration/boot_folder.md#:~:text=documentation%20%3E%20configuration%20%3E%20boot_folder-,The%20boot%20folder,%2C%20macOS%2C%20and%20Linux%20devices.).
According to it, RPi4 basically cares about `start4*.elf`, `kernel7l.img` and the relevant`(BCM2711)` device tree blobs. Experimenting with removing various files confirmed the minimal requirement for a working boot to be-
<pre>
boot
├── bcm2711-rpi-4-b.dtb
├── bootcode.bin
├── cmdline.txt
├── config.txt
├── COPYING.linux
├── fixup4*.dat
├── issue.txt
├── kernel7l.img
├── LICENCE.broadcom
├── <b>overlays</b>
├── start4*.elf

</pre>

## Configuring Headless Raspberry Pi<sup>[[4]](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)</sup>
SSH access to the raspberry pi can can be configured by creating an empty `ssh` file and a `wpa_supplicant.conf` file containing the wifi credentials in the `boot` partition. 
```
touch ssh
```
`wpa_supplicant.conf` example
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert 2 letter ISO 3166-1 country code here>

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```
Once Linux is booted, the Pi should automatically connect to the `SSID` specified.
> Set up a mobile hotspot, so that you can monitor when the pi connects to the network. This also helps in easily retirieving the IP address assigned to the Pi. The default connection identifier is `raspberrypi`

### Connecting via SSH
There is no point setting a VNC as this Linux distrib does not have a desktop, so SSH is the way to go. Raspberry Pi 4 supports `mDNS` which makes things easier as we are not bothered by the exact IP. To check the availability for connecting, make sure your client is on the same network as the Pi and ping it-
```
ping raspberrypi.local
```
If responses are successful, we can initiate an SSH connection by `ssh pi@raspberrypi.local` with the default password being `raspberry`. This should get an SSH session started.

## References
1. [https://www.raspberrypi.org/products/raspberry-pi-4-model-b/](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/)
2. [https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711/README.md](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711/README.md)
3. [https://www.raspberrypi.org/documentation/installation/installing-images/linux.md](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
4. [https://www.raspberrypi.org/documentation/configuration/wireless/headless.md](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)

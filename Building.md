To build a riban fluidbox on Raspberry Pi with PCM5102 I2S audio interface and ST7735R LCD display:

##  OS - Raspbian Buster Lite
* Download image from: https://downloads.raspberrypi.org/raspbian_lite_latest
* Write to uSD:
  * Windows: https://etcher.io
  * Linux: dd if=rasbian-image of=/dev/sdx
  * Add a file named 'ssh' to the boot partion
* Boot Raspberry Pi
* Remote login:
  * ssh pi@raspberrypi.local
  * password: raspberry
* sudo raspi-config
  * Change password
  * Change hostname: fluidbox1
  * Disable serial console, enable serial port
  * Enable SPI
  * Update
* File system
  * sudo apt install usbmount
  * vi /etc/usbmount/usbmount.conf
    * FS_MOUNTOPTIONS="-fstype=vfat,flush,gid=plugdev,dmask=0002,fmask=0113"
* Soundcard and audio
  * sudo vi /boot/config.txt
    * #dtparam=audio=on
    * dtoverlay=hifiberry-dac
  * sudo vi /etc/security/limits.conf
    * @audio - rtprio 90
    * @audio - nice -10
    * @audio - memlock 500000
  * sudo reboot
* TFT Display
  * sudo vi  /etc/modules-load.d/raspberrypi.conf
    * spi_bcm2835
    * fbtft_device
  * sudo vi /etc/modprobe.d/fbtft.conf
    * options fbtft_device name=sainsmart18 rotate=270
* MIDI
  * sudo apt install midisport-firmware
* Development tools
  * sudo apt install git cmake build-essential libfreetype6-dev

## Fluidsynth
* cd ~
* sudo apt install libglib2.0-dev libasound2-dev libsndfile1-dev libreadline-dev
* git clone https://github.com/FluidSynth/fluidsynth.git
* cd fluidsynth
* git checkout v2.1.0
* mkdir build
* cd build
* cmake ..
* make
* sudo make install
		
## fluidbox
* cd ~
* sudo apt install fonts-liberation
* git clone https://github.com/riban-bw/fluidbox.git
* cd fluidbox
* make all
* sudo make install
* sudo reboot

Fluidbox should start, automatically connecting any USB MIDI inputs to the synth engine.
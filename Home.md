Welcome to the beltarray wiki!

=== resources ===

http://raspberrypi.stackexchange.com/questions/9059/toggling-a-gpio-pin-set-as-output

---install raspberry debian----------
from the post installer (raspi-config)
enable ssh server
set timezone
set locale to just US-UTF8 (uncheck US-GB)
---set up wifi------------------------------------
Link for RPi wifi setup:
http://pingbin.com/2012/12/setup-wifi-raspberry-pi/ 

# Your /etc/network/interfaces should look like
auto wlan0
auto eth0

iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet dhcp
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp


#Add this to the end with any other network = {} blocks you have in /etc/wpa_supplicant/wpa_supplicant.conf
network = {
	ssid=outerspace
	psk=MapleRidge
	key_mgmt=WPA-PSK
}
---upgrade all the things-----------

Do this to upgrade all the libraries or else GPIO in python probably won’t work right!
sudo apt-get update
sudp apt-get upgrade
----dev: python turn pins on-------------


----dev: hardware led/transistor circuit ---------
http://elinux.org/RPi_Tutorial_EGHS:LED_output 

----dev: bluetooth---------------
Links for RPi bluetooth listening:
http://www.raspberrypi.org/forums/viewtopic.php?t=72032&p=521149

-----dev: reading compass--------
Links for RPi sensor controling:
http://astrobeano.blogspot.com/2014/01/gy-80-orientation-sensor-on-raspberry-pi.html
http://blog.bitify.co.uk/2013/11/connecting-and-calibrating-hmc5883l.html


Tasks:
Phone components
asking the belt for compass data
turning on the directional array (vibrating)
turn indicators (optional)
connecting over bluetooth
map waypoint calculations (optional)
Pi
receiving commands from bluetooth
responding with data over bluetooth
activating directional array
reading compass
 turn indicators (optional)
the Belt
Attaching Pi
Attaching directional array (vibrators)
Attaching compass
attaching turn indicators (optional)
Attaching battery back

Items:
Pi’s
battery packs
viberators
compass
wireless router for attaching to the Pi’s
laptops
Belt!
glue (hot gun)
all of josh’s stuff
power strips for everything


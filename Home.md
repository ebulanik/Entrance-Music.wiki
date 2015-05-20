Welcome to the Entrance-Music wiki!

Part List

2.1A USB power supply, maybe you already have one. 


Magnetic Door Sensor
http://www.ebay.com/itm/ASR-38B-Wired-Wooden-Door-Window-Sensor-Switch-Home-Security-Magnetic-Alarm-HOT/121607217919?_trksid=p2047675.c100005.m1851&_trkparms=aid%3D222007%26algo%3DSIC.MBE%26ao%3D1%26asc%3D30987%26meid%3D2b2fe9713c204c58b830c9a0f21a71b6%26pid%3D100005%26rk%3D4%26rkt%3D6%26sd%3D271865125506&rt=nc

wifi dongle				
http://www.ebay.com/itm/Tenda-W311MI-NANO-150Mbps-WiFi-Wireless-N-WLAN-150N-USB2-0-Adapter-Stick-Dongle-/280804190629?pt=LH_DefaultDomain_15&hash=item41613be9a5							

4Gb micro SD card with PC adapter
http://www.ebay.com/itm/Micro-SD-2GB-4GB-8GB-16GB-32GB-TF-Memory-Card-For-Samsung-Galaxy-S5-Mini-S5-S4-/131386909948

Raspberry Pi 2 B
http://www.ebay.com/itm/Raspberry-Pi-2-Model-B-1GB-RAM-Latest-Version-2015-6x-Faster-Quad-core-CPU-/231484747463?pt=LH_DefaultDomain_0&hash=item35e590eec7

Speaker
http://www.amazon.com/X-Mini-XAM4-B-Portable-Capsule-Speaker/dp/B001UEBN42

or

http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2047675.m570.l1313.TR0.TRC0.H0.XPhilips+SPA2201%2F10.TRS0&_nkw=Philips+SPA2201%2F10&_sacat=0

Installation

sudo apt-get install libnl-genl-3-dev

sudo apt-get install libssl-dev

sudo apt-get -y install iw

sudo apt-get -y install ethtool

sudo airodump-ng-oui-update

git clone git://git.drogon.net/wiringPi

cd wiringPi

sudo ./build


Run

sudo airmon-ng start wlan0

sudo airodump-ng wlan0mon

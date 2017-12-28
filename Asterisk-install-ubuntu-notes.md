*apt-get install build-essential wget libssl-dev libncurses5-dev libnewt-dev libxml2-dev linux-headers-$(uname -r) libsqlite3-dev uuid-dev git subversion
*sudo su - root
*cd /usr/src/
*wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-14-current.tar.gz
*tar -zxvf asterisk-14-current.tar.gz
*cd asterisk-14.x.y
*./configure
*make clean && make distclean 
*./configure
*make menuselect
*sudo apt-get install libbluetooth-dev
*./configure --with-bluetooth
* also check /etc/asterisk/modules => load => chan_mobile.so
*./configure --libdir=/usr/lib64
*make clean && make distclean
*./configure --libdir=/usr/lib64
*make && make install && make config
*apt-get install libssl-dev

*reference : https://wiki.asterisk.org/wiki/display/AST/New+in+11

*make clean && make distclean
*./configure --disable-asteriskssl --libdir=/usr/lib64 --with-bluetooth
*make
*make install
*make samples
*make config
*make basic-pbx


other steps

sudo apt-get install libncurses5-dev libncursesw5-dev
sudo apt-get install uuid-dev
sudo apt-get install libjansson-dev
sudo apt-get install libxml2-dev
sudo apt-get install libsqlite3-dev
sudo apt-get install libssl-dev
./configure --libdir=/usr/lib64 --with-bluetooth


 B8:98:F7:06:0B:34
GiONEE P5L
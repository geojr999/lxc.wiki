lxc -> https://github.com/lxc/lxc.git
checkout : 1d9188016357dcd8793fcdfaf2377d426bbe7cc9
sudo ./autogen.sh
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
sudo ./configure --host=arm-linux-gnueabihf CC=/usr/bin/arm-linux-gnueabihf-gcc --prefix=/data/lxc --enable-static-binaries
sudo make
sudo make install



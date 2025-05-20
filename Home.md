# Noffz build process
```
stop bluez

sudo apt install -y build-essential autoconf automake libtool pkg-config \
                    libglib2.0-dev libdbus-1-dev libudev-dev libical-dev \
                    libreadline-dev
sudo apt install -y python3-docutils
sudo apt install libspeexdsp-dev
sudo apt install libbluetooth-dev libopenaptx-dev libsbc-dev


./bootstrap
./configure --prefix=/usr --mandir=/usr/share/man --sysconfdir=/etc --localstatedir=/var

make -j$(nproc)

make -j$(nproc) && sudo ./src/bluetoothd -n -d
```
-----------------------------------------------------------------
# On gateworks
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
# On ubu :3 UwU <3

## Sigh.... Add sources for arm64 and specify amd64 to default list
Check your distro and then set repost accordingly  
`sudo nano /etc/apt/sources.list`
```
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-updates main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-security main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports focal-backports main restricted universe multiverse

deb [arch=amd64] http://archive.ubuntu.com/ubuntu focal main restricted universe multiverse
deb [arch=amd64] http://archive.ubuntu.com/ubuntu focal-updates main restricted universe multiverse
deb [arch=amd64] http://archive.ubuntu.com/ubuntu focal-security main restricted universe multiverse
deb [arch=amd64] http://archive.ubuntu.com/ubuntu focal-backports main restricted universe multiverse

```


```
sudo dpkg --add-architecture arm64
sudo apt update
sudo apt install libglib2.0-dev:arm64
sudo apt install -y gcc-aarch64-linux-gnu g++-aarch64-linux-gnu \
    crossbuild-essential-arm64 pkg-config \
    libglib2.0-dev:arm64 libdbus-1-dev:arm64 libudev-dev:arm64 \
    libical-dev:arm64 libreadline-dev:arm64
sudo apt install python3-docutils
sudo apt install libsystemd-dev:arm64
sudo apt install libtool:arm64
```

`make distclean`
Nem baj ha errorra fut. Azt jelenti, hogy még nem futtattad le korábban a ./configure -t
```
export CC=aarch64-linux-gnu-gcc
export CXX=aarch64-linux-gnu-g++
export AR=aarch64-linux-gnu-ar
export AS=aarch64-linux-gnu-as
export LD=aarch64-linux-gnu-ld
export STRIP=aarch64-linux-gnu-strip
export PKG_CONFIG=pkg-config
export PKG_CONFIG_LIBDIR=/usr/lib/aarch64-linux-gnu/pkgconfig:/usr/share/pkgconfig
export PKG_CONFIG_PATH=/usr/lib/aarch64-linux-gnu/pkgconfig
```
```
./bootstrap &&  
./configure --host=aarch64-linux-gnu --prefix=/usr --sysconfdir=/etc --localstatedir=/var --enable-library --enable-experimental &&  
make -j$(nproc)
```
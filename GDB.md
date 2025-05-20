# GDB

GDB (GNU Debugger) is a powerful debugging tool for programs written in C, C++, and other languages. It allows developers to inspect and control the execution of a program to identify and fix bugs.

## Build Bluez for debug
sudo apt update
sudo apt install git build-essential libtool libdbus-1-dev \
  libudev-dev libical-dev libreadline-dev libglib2.0-dev \
  libbluetooth-dev libusb-dev

./bootstrap  # if building from git source (generates configure script)
./configure --prefix=/usr --enable-debug CFLAGS='-g -O0'
make -j$(nproc)
sudo systemctl stop bluetooth
sudo gdb ./src/bluetoothd
(gdb) break dev_disconnected
(gdb) run --nodetach --debug
(gdb) break adapter.c:8524

(gdb) bt      # backtrace
(gdb) info locals
step   # step into
next   # step over
continue   # resume

## GDB basics
### Run gdb  
```
gdb my_program
```

### Set breakpoints 
```
break main
```

### Next line 
```
next
```
### Step into functions 
```
step
```
### Inspect variable
```
print my_variable
```
### Check functions
```
info functions
```
### Inspect variable
```
print my_variable
```
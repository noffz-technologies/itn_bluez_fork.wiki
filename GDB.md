## 🔧 Build BlueZ for Debugging

## Install dependencies 
```
sudo apt update
sudo apt install git build-essential libtool libdbus-1-dev \
  libudev-dev libical-dev libreadline-dev libglib2.0-dev \
  libbluetooth-dev libusb-dev gdb -y
```
### If building from Git source
```./bootstrap   # Generates the 'configure' script```

### Configure with debug options
```./configure --prefix=/usr --enable-debug CFLAGS='-g -O0'```

### Compile
```make -j$(nproc)```

### Good to know stuff

- (gdb) break dev_disconnected  
- (gdb) break adapter.c:8524  
- (gdb) info breakpoints
- (gdb) delete <breakpoint-number>

- (gdb) run --nodetach --debug  

- (gdb) bt      # backtrace  
- (gdb) info locals  
- (gdb) step   # step into  
- (gdb) next   # step over  
- (gdb) continue   # resume  
- (gdb) checkpoint
- (gdb) info checkpoint
- (gdb) restart <chck id>
- (gdb) list

## GDB basics
### Run gdb  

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
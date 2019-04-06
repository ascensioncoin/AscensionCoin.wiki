**QT Build - Linux**

Follow the guide to install wallet on Linux Ubuntu<br><br> 
(Tested on Ubuntu 14.04) VM, 2GB RAM, 20GB HDD)

**Open the Terminal window**

From the sidebar select the '**Search your computer**' icon

![Search your computer](https://i.gyazo.com/3aec3b382062a4671906005a858090de.png)

Type **Terminal** in the search bar, after a few characters the icon will display:

![Open Terminal](https://i.gyazo.com/d887a0b266ee4591a2abe45065491d29.png)

Once you have selected and opened the Terminal window, you are then ready to enter the commands, you must press return after each sets of commands are inputted - there will be some delay whilst the computer works, when you are back to the command prompt after processes have run, you can then move onto the next listed command.

**Install required dependencies**

`sudo apt-get install build-essential libtool autotools-dev autoconf pkg-config libssl-dev libevent-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev libboost-all-dev git libminiupnpc-dev libevent-dev qt5-default`


***Install Berkley DB 4.8***

First try this:
```
sudo apt-get install libdb4.8-dev libdb4.8++-dev
```

If above fails, you'll have to compile it yourself:
```
wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar -xzvf db-4.8.30.NC.tar.gz
cd db-4.8.30.NC/build_unix
../dist/configure --enable-cxx
make
sudo make install
export BDB_INCLUDE_PATH="/usr/local/BerkeleyDB.4.8/include"
export BDB_LIB_PATH="/usr/local/BerkeleyDB.4.8/lib"
sudo ln -s /usr/local/BerkeleyDB.4.8/lib/libdb-4.8.so /usr/lib/libdb-4.8.so
sudo ln -s /usr/local/BerkeleyDB.4.8/lib/libdb_cxx-4.8.so /usr/lib/libdb_cxx-4.8.so
```


***Make sure you have plenty of RAM***

If you have less than 4GB, then create a swap file, or you may get compiler crashing on you. Do this:

```
sudo dd if=/dev/zero of=/swapfile bs=1024 count=4096k
sudo mkswap /swapfile
sudo chown root:root /swapfile
sudo chmod 0600 /swapfile
sudo swapon /swapfile
```

**Clone the AscensionCoin Github repository to your computer**

`git clone https://github.com/ascensioncoin/AscensionCoin`

**Change to the AscensionCoin directory** 

`cd AscensionCoin`

**Compile leveldb and QT wallet**

```
cd src
mkdir obj
cd leveldb
chmod +x build_detect_platform
make clean
make libleveldb.a libmemenv.a
cd ../..
qmake USE_UPNP=- USE_DBUS=1 USE_QRCODE=0 STATIC=1 RELEASE=1 BDB_INCLUDE_PATH=/usr/local/BerkeleyDB.4.8/include BDB_LIB_PATH=/usr/local/BerkeleyDB.4.8/lib
```
Modify Makefile to make official build:

```
LIBS = $(SUBLIBS) -Wl,-Bstatic -L/usr/local/BerkeleyDB.4.8/lib -L/usr/X11R6/lib64 -lminiupnpc /home/ubuntu/AscensionCoin/src/leveldb/libleveldb.a /home/ubuntu/AscensionCoin/src/leveldb/libmemenv.a -lrt -ldb_cxx -lboost_system -lboost_filesystem -lboost_program_options -lboost_thread -lboost_date_time -lboost_chrono -Wl,-Bdynamic -lQt5Widgets -L/usr/lib/x86_64-linux-gnu -lQt5DBus -lQt5Gui -lQt5Core -lpthread -lGL -lqrencode -lssl -lcrypto -Wl,--copy-dt-needed-entries -lz -levent
```

then execute
```
make
```

**Compile daemon**

```
cd src
make -f makefile.unix USE_UPNP=- STATIC=1 CPPFLAGS="-I/usr/local/BerkeleyDB.4.8/include -O2" LDFLAGS="-L/usr/local/BerkeleyDB.4.8/lib"
```

**Remove debug info:**

```
strip ascension-qt
strip src/ascensiond
```

**Sample ascension.conf**

Create file ascension.conf in ".ascension" folder with the following contents (where <USER> and <PASS> are username/password to use for RPC calls)
```
rpcuser=<USER>
rpcpassword=<PASS>
rpcallowip=127.0.0.1
daemon=1
server=1
staking=1
```

# ***Windows***

steps: https://github.com/ascensioncoin/AscensionCoin/blob/master/doc/build-msw.txt



# ***MacOS X***

steps: https://github.com/ascensioncoin/AscensionCoin/blob/master/doc/readme-qt.rst


Compilation problems: https://github.com/gridcoin-community/Gridcoin-Research/pull/800/commits/14c5880ab357367b9bcc16c83922ea14796f3cdf

Edit ascension-qt.pro file:
USE_QRCODE=0
USE_UPNP=-


```
cd leveldb
make
make libmemenv.a
```

Run qmake: `/Users/user/Qt/5.10.1/clang_64/bin/qmake RELEASE=1`

then

`make`

then execute ./macdeploy.sh

More info: https://doc.qt.io/qt-5.11/osx-deployment.html


# Packaging
```
tar -czvf AscensionUbuntu310.tar.gz ascension-qt
```
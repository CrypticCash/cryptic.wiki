# Dependencies:
 
`sudo apt-get install git `

`sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils`

`sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev`

`sudo apt-get install libboost-all-dev`

`sudo apt-get install software-properties-common`

`sudo add-apt-repository ppa:bitcoin/bitcoin`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`

`sudo apt-get install libminiupnpc-dev`

`sudo apt-get install libzmq3-dev`

`sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler`


# Testing
Testing and code review is the bottleneck for development; we get more pull requests than we can review and test. Please be patient and help out, and remember this is a security-critical project where any mistake might cost people lots of money.
### Download Cryptic Cash

`git clone https://github.com/CrypticCash/cryptic.git`

### Compile Wallet Daemon

`cd cryptic/src/leveldb`

`chmod 775 build_detect_platform `

`sudo make libleveldb.a libmemenv.a`

`cd ..`
 
### To compile and run them:

`make -f makefile.unix USE_UPNP=1 USE_QRCODE=1 USE_UPNP=1`

`sudo ./crypticd`

### You will get a message stating there is no configuration file.

`sudo nano ~/.cryptic/cryptic.conf`

#### Add follw infor and Save the file.

> rpcuser=youruser

> rpcpassword=yourpassword

> rpcallowip=127.0.0.1

> rpcport=2300

> daemon=1

> server=1

> gen=0

> addnode=164.138.217.90

> addnode=62.176.117.67

> addnode=164.138.216.95

> addnode=185.203.116.210

> addnode=159.65.193.255

> addnode=125.2.87.220

`sudo ./crypticd`


### Compile Qt Wallet

`cd ..`

`qmake USE_UPNP=-`

`make`

### [Cryptic Cash Block Explorer](http://explorer.crypticcash.org)
### www.crypticcash.org
### www.explorer.crypticcash.org
### www.wallet.crypticcash.org
### www.paperwallet.crypticcash.org
### www.pool.crypticcash.org
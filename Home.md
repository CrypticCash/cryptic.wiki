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

### Automated Testing
Developers are strongly encouraged to write unit tests for new code, and to submit new unit tests for old code.

Unit tests for the core code are in src/test/. To compile and run them:

`cd src; make -f makefile.unix test`
`Unit tests for the GUI code are in src/qt/test/. `

### To compile and run them:

`qmake BITCOIN_QT_TEST=1 -o Makefile.test bitcoin-qt.pro`
`make -f Makefile.test`
`./cryptic-qt_test`

### Compile Wallet Daemon

`cd cryptic/`

`cd cryptic/src/leveldb`

`chmod 775 build_detect_platform `

`sudo make libleveldb.a libmemenv.a`

`cd ..`

`$make -f makefile.unix USE_UPNP=1 USE_QRCODE=1 USE_UPNP=1`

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

> addnode=62.176.117.67

> addnode=159.65.193.255

> addnode=125.2.87.220

`sudo ./crypticd`

### Compile Qt Wallet
![Cryptic Cash Wallet](https://pbs.twimg.com/media/DcWf00DX4AAiq5G.jpg)

`cd ..`

`qmake USE_UPNP=-`

`make`

### Cryptic Mining Pool: http://164.138.217.90
### Cryptic Mining Pool: http://164.138.217.156/

### STRATUM SERVERS

`-o stratum+tcp://164.138.217.90:3433 -u <WALLET_ADDRESS> -p x`

<WALLET_ADDRESS> should be valid for the currency you mine. DO NOT USE a BTC address here, the auto exchange is disabled!
As optional password, you can use -p c=<SYMBOL> if yiimp does not set the currency correctly on the Wallet page.
See the "Pool Status" area on the right for PORT numbers. Algorithms without associated coins are disabled.


### CRYPTIC BLOCK EXPLORER http://159.65.193.255
### CRYPTIC BLOCK EXPLORER http://164.138.216.95
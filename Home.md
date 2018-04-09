# Dependencies:
 
> sudo apt-get install git
>  
> sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
>  
> sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
>  
> sudo apt-get install libboost-all-dev
>  
> sudo apt-get install software-properties-common
>  
> sudo add-apt-repository ppa:bitcoin/bitcoin
>  
> sudo apt-get update
>  
> sudo apt-get install libdb4.8-dev libdb4.8++-dev
>  
> sudo apt-get install libminiupnpc-dev
>  
> sudo apt-get install libzmq3-dev
>  
> sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler


Testing
Testing and code review is the bottleneck for development; we get more pull requests than we can review and test. Please be patient and help out, and remember this is a security-critical project where any mistake might cost people lots of money.

Automated Testing
Developers are strongly encouraged to write unit tests for new code, and to submit new unit tests for old code.

Unit tests for the core code are in src/test/. To compile and run them:

cd src; make -f makefile.unix test
Unit tests for the GUI code are in src/qt/test/. To compile and run them:

qmake BITCOIN_QT_TEST=1 -o Makefile.test bitcoin-qt.pro
make -f Makefile.test
./cryptic-qt_test


Cryptic Explorer : http://164.138.217.90:3001


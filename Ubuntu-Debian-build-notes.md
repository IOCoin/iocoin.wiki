###Building iocoind on ubuntu/debian
    apt-get install build-essential libdb++-dev libboost-all-dev libminiupnpc-dev libssl-dev
    cd src/
    make -f makefile.unix
    cp iocoind /opt/iocoin/iocoind
    ln -s /opt/iocoin/iocoind /usr/local/bin/iocoind

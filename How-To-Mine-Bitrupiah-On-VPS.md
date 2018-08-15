**Running linux wallet on VPS**

Rent a VPS running Ubuntu 14.04 server.

Update your VPS using the following commands.

sudo apt-get update

sudo apt-get upgrade


Install the necessary dependencies using the following commands.

sudo apt-get install build-essential libssl-dev libdb-dev libdb++-dev libboost-all-dev git libssl1.0.0-dbg

sudo apt-get install libdb-dev libdb++-dev libboost-all-dev libminiupnpc-dev libminiupnpc-dev libevent-dev libcrypto++-dev libgmp3-dev


Download the deamon linux wallet file and upload it using SCP/Filezilla. 

Extract the tar file using the following command.

tar -xzvf bitrupiah-daemon-linux.tar.gz



**Install the daemon.**

chmod +x bitrupiahd

sudo mv bitrupiahd /usr/bin/


Create the config file.

mkdir $HOME/.bitrupiah

vi $HOME/.bitrupiah/bitrupiah.conf


Paste the following lines in bitrupiah.conf.

rpcuser=rpc_user

rpcpassword=12345678qwertyuio

rpcallowip=127.0.0.1

listen=1

server=1

txindex=1

daemon=1



**Start your node with the following command.**

bitrupiahd
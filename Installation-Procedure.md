#Installation

1. Install MongoDB
  * https://www.mongodb.com/download-center?jmp=homepage#community


1. Start MongoDB server 
  * https://docs.mongodb.com/manual/reference/program/mongod/

1. Download BitCluster exported database
  * [magnet:?xt=urn:btih:6654FEEF6D7B4BCDC8DD1CCB89F0403108939BDF](magnet:?xt=urn:btih:6654FEEF6D7B4BCDC8DD1CCB89F0403108939BDF)
	
1. Restore the BitCluster exported database using mongorestore utility in the database named `bitcoin`
  * https://docs.mongodb.com/manual/reference/program/mongorestore/

1. Modify settings.py and set `db_server` and `db_port` options.

1. Install Python 3 
  * https://www.python.org/download/releases/3.0/

1. Install python dependencies
  * `pip install flask pyMongo python-bitcoinlib`

1. Start the website or the web API
  * Website : `python start_website.py`
  * Web API : `python start_webapi.py`
	



***

### Creating the database from scratch
**Ignore this section if you downloaded the database by torrent. 
It is recommanded to download and restore the database either then building it from scratch**

1. Download and install Bitcoin core
  * https://bitcoin.org/en/download

1. Create a Bitcoin.conf configuration file
  * https://en.bitcoin.it/wiki/Running_Bitcoin#Bitcoin.conf_Configuration_File

1. Set or add in your Bitcoin.conf file the following options:
  ```
	 server=1
	 rpcallowip=<Put the allowed ip addresses here>
	 rpcport=8332
	 txindex=1
	 rpcuser=<set a username of your choice>
	 rpcpassword=<set a long and complex password>
  ```
	 
1. Start bitcoind
  * Wait until the blockchain have been completely downloaded on your computer (see bitcoind debug.log file for progress)

1. Start build_cluter.py

1. Start map_money.py
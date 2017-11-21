 
 _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
Create Swap File. 

1.Create a 2 GB Swap file

      sudo fallocate -l 2G /swapfile

2.Confirm creation of 2 GB Swap File

     ls -lh /swapfile


3.Set Permissions on Swap File

     sudo chmod 600 /swapfile

4.Enable the Swap File

     sudo mkswap /swapfile
     sudo swapon /swapfile

5.Make Changes Permanent

    echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

6.Confirm Changes

    free -h
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
Install Xios Application on VPS

1. Install Dependencies

    libssl-dev libdb++-dev libboost-all-dev libcrypto++-dev libqrencode-dev libminiupnpc-dev libgmp-dev libgmp3-  dev autoconf autogen automake libtool

2. Clone Repo

    git clone https://github.com/ButterRose/Xios.git xios

3. Create executable
	
        cd xios/src
	sudo make -f makefile.unix
 _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
Install Xios Application on VPS
1. Install Dependencies
	libssl-dev libdb++-dev libboost-all-dev libcrypto++-dev libqrencode-dev libminiupnpc-dev libgmp-dev libgmp3-dev autoconf autogen automake libtool
2. Clone Repo
	git clone https://github.com/ButterRose/Xios.git xios
3. Create executable
	cd xios/src
	sudo make -f makefile.unix

4. Confirm Executable is Installed
	cd xios/src
	ls -a
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
Configure XIOS VPS Application

1. Create XIOS configuration file

sudo vi $HOME/.XIOS/XIOS.conf

2. Populate missing information in XIOS.conf file

	rpcuser=<ANY user>
	rpcpassword=<ANY password>

3.Start XIOSd Application

	Start Xios executable
	./XIOSd -daemon	

4. Wait for Blockchain Sync
	./XIOSd getmininginfo
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
5.Generate The Private Key - (make sure to save it )
  
	Navigate to the folder with the XIOS executable 
		cd xios/src

		./XIOSd masternode genkey 

6.Stop the Xios Application

		./XIOSd stop

7.Update the Xios Configuration File
		sudo vi $HOME/.XIOS/XIOS.conf

Update the File as follows

rpcuser=<ANY user>
rpcpassword=<ANY password>
rpcallowip=127.0.0.1
listen=1
server=1
daemon=1
staking=0
logtimestamps=1
port=
masternode=1
masternodeaddr= 
masternodeprivkey= 


8.  Start XIOSd Application

	Start Xios executable
	./XIOSd -daemon	
9. Confirm Application is Running
	top
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 


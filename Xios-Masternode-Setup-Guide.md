# Accompanying Video Tutorial @ https://www.youtube.com/playlist?list=PLlcdv7K4hW23LPSFm1B3HbbNxBh5XzVEU

# Create Swap File

1.Create a 2 GB Swap file

`sudo fallocate -l 2G /swapfile`

2.Confirm creation of 2 GB Swap File

`ls -lh /swapfile`


3.Set Permissions on Swap File

`sudo chmod 600 /swapfile`

4.Enable the Swap File

`sudo mkswap /swapfile`
`sudo swapon /swapfile`

5.Make Changes Permanent

`echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab`

6.Confirm Changes

`free -h`
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
# Install XIOS Application on VPS


1.Install Dependencies

` sudo apt-get -y update && sudo apt-get -y install build-essential libssl-dev libdb++-dev libboost-all-dev libcrypto++-dev libqrencode-dev libminiupnpc-dev libgmp-dev libgmp3-dev autoconf autogen automake libtool`

2.Clone Repo

`git clone https://github.com/ButterRose/Xios.git xios`

If the primary git hub repo is down, use the following secondary option:

`git clone https://github.com/davembg/xios`

3.Create executable

`cd xios/src`

`sudo make -f makefile.unix`
  _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
##  Configure XIOS VPS Application

1. Create XIOS configuration file

`cd`

`mkdir .XIOS1`

`cd .XIOS1`

`vi XIOS.conf`

2. Populate missing information in XIOS.conf file

`rpcuser=<ANY user>`

`rpcpassword=<ANY password>`

3.Start XIOSd Application

	 
`./XIOSd -daemon	`

4. Wait for Blockchain Sync

.`/XIOSd getmininginfo`
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
# Generate The Private Key - (make sure to save it)
  
5.Navigate to the folder with the XIOS executable 
		
`cd xios/src`

`./XIOSd masternode genkey `

6.Stop the XIOS Application

`./XIOSd stop`

7.Update the XIOS Configuration File

`sudo vi $HOME/.XIOS/XIOS.conf`

Update the File as follows:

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

`./XIOSd -daemon	`

9. Confirm Application is Running

`top`
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

# Windows Wallet Configuration

    rpcuser=randomuser
    rpcpassword=randompassword
    rpcallowip=127.0.0.1
    listen=1
    server=1
    daemon=1
    staking=0
    logtimestamps=1
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
Adding Additional Masternodes to your Linux VPS

1. Create a folder for the masternode
	make sure you are at the root of the server 

			 cd 
			 mkdir .XIOS1




2. Copy XIOSd Application file to usr/local/bin

	go to xios/src folder
		
                     cd xios/src

	copy the XIOSd application to the all user directory
		
                     sudo cp XIOSd /usr/local/bin

	confirm the file has been copied successfully

 		cd /usr/local/bin
		ls -a

You can now run all the masternode commands from the root directory.



2. Create Masternode Configuration 

	Launch the Editor from the root
	
        vi .XIOS1/XIOS.conf

Update the configuration file with the following information:

         rpcuser=<ANY user>
         rpcpassword=<ANY password>
         rpcallowip=127.0.0.1
         rpcport=4500
         listen=1
         server=1
         daemon=1
         staking=0
         logtimestamps=1
         port=9001


3. Start the Xios Application

	`XIOSd -datadir=/root/.XIOS1 -config=/root/.XIOS1/XIOS.conf -daemon`

4. Wait for Blockchain Sync

	`XIOSd -datadir=/root/.XIOS1 -config=/root/.XIOS1/XIOS.conf getmininginfo`

5. Generate The Private Key (make sure to save it)!

	`XIOSd -datadir=/root/.XIOS1 -config=/root/.XIOS1/XIOS.conf masternode genkey`

			 

6. Update the configuration file

	Launch the Editor from the root
			
                        vi .XIOS1/XIOS.conf

Add:

                         masternode=1
                         masternodeaddr=
                         masternodeprivkey= 


7. Restart the Service

				XIOSd -datadir=/root/.XIOS1 -config=/root/.XIOS1/XIOS.conf stop

				XIOSd -datadir=/root/.XIOS1 -config=/root/.XIOS1/XIOS.conf -daemon

		










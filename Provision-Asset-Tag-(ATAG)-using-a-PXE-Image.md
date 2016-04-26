## 1.- Pre-requisites
 Before to create the image you will need to install the following packages:

- make
- gcc
- trousers
- trousers-dbg
- sshpass
- ipmitool
- dos2unix
- nmap
- nfs-common
- expect
- jq

In order to install the packages described above execute the following commands:

	$ sudo apt-get update
	$ sudo apt-get install make gcc trousers trousers-dbg sshpass ipmitool dos2unix nmap nfs-common expect jq -y

Also you will need to download the following packages to your host:

-  [tpm-patched-tools (github repo)](https://github.com/opencit/opencit-contrib)
-  [trousers_0.3.13-3_amd64.deb](https://launchpad.net/ubuntu/+source/trousers/0.3.13-3/+build/6538781/+files/trousers_0.3.13-3_amd64.deb)
-  [libtspi1\_0.3.13-3_amd64.deb](https://launchpad.net/ubuntu/+source/trousers/0.3.13-3/+build/6538781/+files/libtspi1_0.3.13-3_amd64.deb)
-  [libtspi-dev\_0.3.13-3_amd64.deb](	https://launchpad.net/ubuntu/+source/trousers/0.3.13-3/+build/6538781/+files/libtspi-dev_0.3.13-3_amd64.deb)
-  [trousers-dbg\_0.3.13-3_amd64.deb](	https://launchpad.net/ubuntu/+source/trousers/0.3.13-3/+build/6538781/+files/trousers-dbg_0.3.13-3_amd64.deb)
-  tpa.sh - you should transfer the script from your attestation server, you can find it at ```/opencit/services/mtwilson-tag-setup/src/main/resources/tpa.sh``` 
or ```/opencit/services/mtwilson-tag-setup/target/classes/tpa.sh```

In order to install the packages in your terminal execute the following commands:

		$ sudo dpkg -i trousers_0.3.13-3_amd64.deb
		$ sudo dpkg -i libtspi1_0.3.13-3_amd64.deb
		$ sudo dpkg -i libtspi-dev_0.3.13-3_amd64.deb
		$ sudo apt-get install -f
		$ sudo dpkg -i trousers-dbg_0.3.13-3_amd64.deb
		$ sudo chmod +x install-patched-tpm-tools.bin
	    $ sudo ./install-patched-tpm-tools.bin
		$ sudo cp tpa.sh /usr/bin/


tpa.sh script should be executed automatically at startup to do so you will need to update the ```/etc/rc.local``` file adding the location where tpa.sh script is located just as is showed in the example below.

		#!/bin/sh -e
		#
		# rc.local
		#
		# This script is executed at the end of each multiuser runlevel.
		# Make sure that the script will "exit 0" on success or any other
		# value on error.
		#
		# In order to enable or disable this script just change the execution
		# bits.
		#
		# By default this script does nothing.
		/usr/bin/tpa.sh
		exit 0



## 2.- Create the PXE Image

In order to create the PXE Image you must install a tool to do so, we are going to install "Relinux" for our purposes but you are able to install any other tool.

Below are described the steps you need to perform in order to install and generate the PXE image using "Relinux"

1. On your system download the following file ```relinux_03.0a2.tar.gz``` you can get it accessing the launchpad page for "Relinux" https://launchpad.net/relinux/+milestone/0.3.0a2

2. Uncompressed the file 

		$ sudo tar –xvzf relinux_0.3.0a2.tar.gz

3. Copy all the content to usr/ 
	
		$ sudo cp -R usr /
4. Copy all the content to etc/

		$ sudo cp -R etc /

5. Create a configuration file, Type in a terminal the following commands

		$ sudo cp /etc/relinux/relinux.conf ./relinux.conf

		$ sudo sed -i 's:EXCLUDES="\(.*\)":EXCLUDES="\1 '`readlink -f ./relinux.conf`'":g' ./relinux.conf

6. Execute the following command to know where your configuration file is located.
	
		$ sudo readlink -f ./relinux.conf

7. Ensure Relinux is working by executing the following command. All the available options for relinux should be displayed

		$ sudo relinux

>**Note**: It's possible you will see some [FAIL] messages this is probably fine only if they are related with the check of the packages, if you see a [FAIL] on the installation of any packages something could be wrong.

8. Execute relinux fullclean command

		$ sudo relinux fullclean

9. Execute the following command in order to generate a new image

		$ sudo relinux iso relinux.conf

>Note: A new ISO will be created into the following path ```/home/relinux/```

  

## 3.- PXE image Configuration

Prerequisites:

 - A working iPXE server with supporting technologies and an NFS share.
 - A deployed instance of the Asset Tag Management Service.
 - The Asset Tag provisioning image 
 - The TPM for any hosts to be provisioned using the “pull” method must be in the “clear” state with TXT  activated.

>**Note**: If provisioning a host running the Trust Agent using the Pull method and the host is already registered for attestation in Open CIT, the TPM ownership does NOT need to be cleared. For Trust Agent hosts, simply boot to PXE, allow the script to run, and then boot back into the normal OS.
In order to complete this step you will need to copy the ISO to your PXE Server and extract the files you need in order to boot up. 

 1. Extract the contents of assettag.iso and copy the “casper” folder to the NFS share directory on the PXE server.
 2. Copy SSL certificate from your Asset Tag Management server (located in /etc/intel/cloudsecurity/ssl.crt.pem) to the PXE server and place it in the NFS share directory of the PXE server.
 3. change the permissions to the certificate

		$ sudo chmod +r ssl.crt.pem

 4. On your PXE server, edit **/tftpboot/ipxe/bootloader.cfg** and add the following arguments:

		atag_cert='http://<PXE IP Address>/<nfsshare>/ssl.crt.pem'
		atag_username='admin'
		atag_password='password'
		xml='<Path_To_XML>'
		atag_server='http://<IP Address>:<Port>/mtwilson/v2'

>**Note**: Replace with the IP address or hostname of the PXE server. Replace with the path to the NFS share. Replace and with the IP address or hostname and port of the Asset Tag Management server on the PXE network. 

sample bootloader.cfg below:
 
	 #!ipxe bootloader.cfg
	
	cpuid --ext 29 && set arch ia32e || set arch ia32
	echo !!!!PXEBooting to Assettag Provisioning Agent..!!!!
	sleep 2
	set nfs-root=<PXE_Server_IP>:/var/www/nfsshare
	kernel nfs://<PXE_Server_IP>/var/www/nfsshare/casper/vmlinuz
	initrd nfs://<PXE_Server_IP>/var/www/nfsshare/casper/initrd.gz
	echo got the initrd and vmlinuz kernel
	sleep 2
	echo now booting...
	sleep 1
	echo .....
	imgargs vmlinuz root=/dev/nfs boot=casper netboot=nfs nfsroot=<PXE_server_IP>:/var/www/nfsshare atag_username='admin' atag_password='password' atag_cert='http://<PXE_server_IP>/nfsshare/ ssl.crt.pem ' atag_xml='<path_to_xml>' atag_server='http://<Asset Tag Server IP>:<Asset Tag Server Port>/mtwilson/v2'
	boot
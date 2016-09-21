#Prepare the Build Environment

The following guide was tested on an Ubuntu 14.04 host. Make sure you update your proxy settings if it's required.

###Installing Required Packages

    cd /root
    apt-get update
    apt-get install ssh ant makeself git make gcc g++ openssl libssl-dev unzip nsis zip -y

###Installing Java Development Kit###

Download the JDK from:

	http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html#jdk-7u51-oth-JPR

Download the following file: *jdk-7u51-linux-x64.tar.gz*

Systems usually come with a default Java, we need to update at least the ones used by CIT compilation. Run the following commands to set it up correctly on the system:

	mv jdk-7u51-linux-x64.tar.gz jdk-1.7.0_51-linux-x64.tar.gz
	gzip -dc jdk-1.7.0_51-linux-x64.tar.gz | tar xf -
	mv jdk1.7.0_51 /usr/lib/jvm  #Create the jvm directory if it doesn't exist already
	cd /etc/alternatives/ #if java/javac symlinks already exist here, delete them first
	ln -s /usr/lib/jvm/jdk1.7.0_51/bin/java
	ln -s /usr/lib/jvm/jdk1.7.0_51/bin/javac
	cd  /usr/bin/ #if java/javac symlinks already exist here, delete them first
	ln -s /etc/alternatives/java
	ln -s /etc/alternatives/javac
	
###Installing Apache Maven 3.3.3 
Download binary from repository using the following command:

    wget http://archive.apache.org/dist/maven/maven-3/3.3.1/binaries/apache-maven-3.3.1-bin.zip

Unzip the file

    unzip apache-maven-3.3.1-bin.zip

Move the application directory to /usr/local

    mv apache-maven-3.3.1 /usr/local

###Edit settings.xml

If you need proxy settings, you can do so in your /usr/local/apache-maven-3.3.1/conf/settings.xml file, it's located in the 'conf' directory of your maven app directory:

    <proxy>
    	<id>YourProxyId</id>
		<active>true</active>
		<protocol>http</protocol>
		<host>YourProxyIP</host>
		<port>YourProxyPort</port>		
	</proxy>
        


###Modify Environment Files
Add environment variables to ~/.bashrc
	
	JAVA_HOME=/usr/lib/jvm/jdk1.7.0_51
	export JAVA_HOME
	PATH=$PATH:$JAVA_HOME
    export M2_HOME=/usr/local/apache-maven-3.3.1
    export M2=$M2_HOME/bin
    export MAVEN_OPTS="-Xmx1024m -XX:MaxPermSize=1024m"
    PATH=$PATH:$M2
    
You should restart your session so the environment variables are loaded correctly. Once you login again, verify maven installation

    mvn –version

.
#CIT Source Code

###Download the source code
The source code must be downloaded at /root, when you clone the default branch is master, use this if you want the latest code published.

    git clone https://github.com/opencit/opencit-external-artifacts/
    git clone https://github.com/opencit/opencit-util/
    git clone https://github.com/opencit/opencit/    

###Build the source code
Now we must build the source code in the following order

1. External Artifacts [opencit-external-artifacts]
1. Util Project [opencit-util]
1. Open CIT [opencit]

**Note**: External Artifacts requires additional steps to build, please see it's [Readme.md](https://github.com/opencit/opencit-external-artifacts) file for more information on how to build this project.

You run ant to build each project

    cd /root
    cd /root/opencit-external-artifacts
    ant
	cd ..
    cd /root/opencit-util
    ant
	cd ..
    cd /root/opencit
    ant

Make sure all 3 builds are successful. 

See the [Open CIT 2.1 Server Product Guide](https://github.com/opencit/opencit/wiki/Open-CIT-2.1---Server-Product-Guide) for instructions on how to install.
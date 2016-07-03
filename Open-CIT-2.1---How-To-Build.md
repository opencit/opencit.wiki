#Prepare the Build Environment

The following guide was tested on an Ubuntu 14.04 host. Make sure you update your proxy settings if it's required.

###Installing Required Packages

    apt-get update
    apt-get install openjdk-7-jdk ssh ant makeself git make gcc g++ openssl libssl-dev unzip nsis zip -y

###Update symlinks
Systems usually come with a default Java, we need to update at least the ones used by CIT compilation. Check symlinks in /etc/alternatives and update them to point to the openjdk directories:

    cd /etc/alternatives
    rm java
    rm javac
    ln -s /usr/lib/jvm/java-7-openjdk-amd64/bin/java
    ln -s /usr/lib/jvm/java-7-openjdk-amd64/bin/javac

**Note**: This is only required if the system currently doesn't point to openjdk.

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

    cd /root/opencit-external-artifacts
    ant
    cd /root/opencit-util
    ant
    cd /root/opencit
    ant

Make sure all 3 builds are successful. 

See the [Open CIT 2.1 Server Product Guide](https://github.com/opencit/opencit/wiki/Open-CIT-2.1---Server-Product-Guide) for instructions on how to install.
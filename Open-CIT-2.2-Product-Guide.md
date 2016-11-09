#Contents
* [1.0 Introduction](#10-introduction)
	* [1.1 Audience](#11-audience)	
	* [1.2 Overview](#12-overview)	
	* [1.3 The Chain of Trust](#13-the-chain-of-trust)
	* [1.4 Deployment Scenarios](#14-deployment-scenarios)	
	* [1.5 Workflow](#15-workflow)	
* [2.0 Intel® Cloud Integrity Technology Components](#20-intel-cloud-integrity-technology-components)	
	* [2.1 Attestation Server](#21-attestation-server)	
	* [2.2 Trust Agent](#22-trust-agent)	
* [3.0 Intel® Cloud Integrity Technology Setup](#30-intel-cloud-integrity-technology-setup)	
	* [3.1 Preparing the Build Environment](#31-preparing-the-build-environment)	
		* [3.1.1 Installing the Required Packages](#311-installing-the-required-packages)	
		* [3.1.2 Installing the Java Development Kit (JDK)](#312-installing-the-java-development-kit-jdk)	
		* [3.1.3 Installing Apache Maven 3.3.3](#313-installing-apache-maven-333)	
		* [3.1.4 Editing setting.xml](#314-editing-settingxml)
		* [3.1.5 Modifying Environment Files](#315-modifying-environment-files)	
	* [3.2 Intel® CIT Source Code](#32-intel-cit-source-code)	
		* [3.2.1 Downloading the Source Code](#321-downloading-the-source-code)	
		* [3.2.2 Building the Source Code](#322-building-the-source-code)	
	* [3.3 Building External Artifacts](#33-building-external-artifacts)	
		* [3.3.1 Prerequisites](#331-prerequisites)	
		* [3.3.2 Build](#332-build)	
		* [3.3.3 Binary Locations](#333-binary-locations)	
	* [3.4 Installing the Attestation Server](#34-installing-the-attestation-server)	
		* [3.4.1 Package Dependencies](#341-package-dependencies)	
		* [3.4.2 Supported Operating Systems](#342-supported-operating-systems)	
		* [3.4.3 Recommended Hardware](#343-recommended-hardware)	
		* [3.4.4 Installation](#344-installation)	
	* [3.5 Installing the Trust Agent](#35-installing-the-trust-agent)	
		* [3.5.1 Installing the Trust Agent - Linux (TPM 1.2)](#351-installing-the-trust-agent---linux-tpm-12)
			* [3.5.1.1 Package Dependencies](#3511-package-dependencies)
			* [3.5.1.2 Supported Operating Systems](#3512-supported-operating-systems)
			* [3.5.1.3 Prerequisites](#3513-prerequisites)
			* [3.5.1.4 Installation](#3514-installation)
		* [3.5.2 Installing the Trust Agent - Linux (TPM 2.0)](#352-installing-the-trust-agent---linux-tpm-20)
			* [3.5.2.1 Package Dependencies](#3521-package-dependencies)
			* [3.5.2.2 Supported Operating Systems](#3522-supported-operating-systems)
			* [3.5.2.3 Prerequisites](#3523-prerequisites)
			* [3.5.2.4 Installation](#3524-installation)
		* [3.5.3 Installing the Trust Agent - Windows (TPM 1.2/2.0)](#353-installing-the-trust-agent---windows-tpm-1220)
			* [3.5.3.1 Package Dependencies](#3531-package-dependencies)
			* [3.5.3.2 Supported Operating Systems](#3532-supported-operating-systems)
			* [3.5.3.3 Prerequisites](#3533-prerequisites)
			* [3.5.3.4 Installation](#3534-installation)
* [4.0 Getting Started](#40----getting-started)	
	* [4.1 Portal Overview](#41---portal-overview)	
	* [4.2 Whitelist](#42-whitelist)	
		* [4.2.1 Importing Whitelist MLEs](#421-importing-whitelist-mles)	
		* [4.2.2 Importing Whitelist MLE Values from a Windows Trust Agent Host](#422-importing-whitelist-mle-values-from-a-windows-trust-agent-host)	
		* [4.2.3 Importing Whitelist MLE Values from a KVM or Xen Trust Agent Host](#423-importing-whitelist-mle-values-from-a-kvm-or-xen-trust-agent-host)	
		* [4.2.4 Importing Whitelist MLE Values from a Citrix Xen Trust Agent Host](#424-importing-whitelist-mle-values-from-a-citrix-xen-trust-agent-host)	
		* [4.2.5 Importing Whitelist MLE Values from an ESXi Host](#425-importing-whitelist-mle-values-from-an-esxi-host)	
		* [4.2.6 Edit/View MLE](#426-editview-mle)	
		* [4.2.7 Edit OS](#427-edit-os)	
		* [4.2.8 Edit OEM](#428-edit-oem)	
	* [4.3 Host Management](#43-host-management)	
		* [4.3.1 Importing Hosts](#431-importing-hosts)	
		* [4.3.2 Registering Hosts Using a Flat File](#432-registering-hosts-using-a-flat-file)	
		* [4.3.3 Registering ESXi Hosts by Cluster](#433-registering-esxi-hosts-by-cluster)	
		* [4.3.4 Manual Host Registration](#434-manual-host-registration)	
		* [4.3.5 Trust Dashboard](#435-trust-dashboard)	
		* [4.3.6 Trust Assertion Details](#436-trust-assertion-details)	
		* [4.3.7 Trust Report](#437-trust-report)	
		* [4.3.8 Asset Tag Provisioning](#438-asset-tag-provisioning)
			* [4.3.8.1 Push Provisioning Method (Manual Certificate Creation)](#4381-push-provisioning-method-manual-certificate-creation)
			* [4.3.8.2 Push Provisioning Method (Automated)](#4382-push-provisioning-method-automated)
			* [4.3.8.3 Pull Provisioning Method](#4383-pull-provisioning-method)
			* [4.3.8.4 PXE Image Configuration (Pull Provisioning)](#4384-pxe-image-configuration-pull-provisioning)
			* [4.3.8.5 Asset Tag Provisioning Agent Script (PXE)](#4385-asset-tag-provisioning-agent-script-pxe)
			* [4.3.8.6 Asset Tag Visibility and Attestation](#4386-asset-tag-visibility-and-attestation)
		* [4.3.9	Bulk Trust Refresh](#439-bulk-trust-refresh)
		* [4.3.10	Reports](#4310-reports)	
		* [4.3.11	Administration](#4311-administration)	
			* [4.3.11.1 User Account Registration](#43111-user-account-registration)
			* [4.3.11.2 Description of Intel® Cloud Integrity Technology Roles](#43112-description-of-intel-cloud-integrity-technology-roles)
			* [4.3.11.3 New User Creation](#43113-new-user-creation)
* [5.0 Configuration](#50-configuration)	
	* [5.1 PCR Definitions](#51-pcr-definitions)	
	* [5.2 Tested Platforms](#52-tested-platforms)	
	* [5.3 Whitelisting Guidelines](#53-whitelisting-guidelines)
	* [5.4 MLE Administration](#54-mle-administration)	
	* [5.5 TLS Policy Overview](#55-tls-policy-overview)	
		* [5.5.1 TLS Policy Types](#551-tls-policy-types)	
		* [5.5.2 Policy Scope](#552-policy-scope)	
		* [5.5.3 Default Policy Selection](#553-default-policy-selection)
		* [5.5.4 Intel® Cloud Integrity Technology 1.x Behavior](#554-intel-cloud-integrity-technology-1x-behavior)
	* [5.6 Database Configuration for Remote Database Servers](#56-database-configuration-for-remote-database-servers)
	* [5.7 SSL Changes from Intel® CIT 1.x to Intel® CIT 2.x](#57-ssl-changes-from-intel-cit-1x-to-intel-cit-2x)	
	* [5.8 Command-Line Interface](#58-command-line-interface)
		* [5.8.1 Attestation Service](#581-attestation-service)	
			* [5.8.1.1 Check Server Version](#5811-check-server-version)
			* [5.8.1.2 Check Server Status](#5812-check-server-status)
			* [5.8.1.3 Start and Stop the Server](#5813-start-and-stop-the-server)
			* [5.8.1.4 Change the Database Password and Update Configuration Files](#5814-change-the-database-password-and-update-configuration-files)
			* [5.8.1.5 Output Attestation Service SSH Key and SAML Certificate Fingerprints](#5815-output-attestation-service-ssh-key-and-saml-certificate-fingerprints)
			* [5.8.1.6 Detect and Output Currently-Installed Version of and Installation Location Java](#5816-detect-and-output-currently-installed-version-of-and-installation-location-java)
			* [5.8.1.7 Detect and Output Currently Installed Version and installation location of Tomcat](#5817-detect-and-output-currently-installed-version-and-installation-location-of-tomcat)
			* [5.8.1.8 Generate a New Tomcat SSL Certificate](#5818-generate-a-new-tomcat-ssl-certificate)
			* [5.8.1.9 Check the Status of the Tomcat Web Server](#5819-check-the-status-of-the-tomcat-web-server)
			* [5.8.1.10 Backup and Restore All Keys, Certificates, and Secrets Used by the Attestation Service](#58110-backup-and-restore-all-keys-certificates-and-secrets-used-by-the-attestation-service)
			* [5.8.1.11 Execute All Setup Tasks](#58111-execute-all-setup-tasks)
			* [5.8.1.12 Execute Specific Setup Tasks](#58112-execute-specific-setup-tasks)
			* [5.8.1.13 Validate a Setup Task Without Executing It](#58113-validate-a-setup-task-without-executing-it)
			* [5.8.1.14 Force Execution of a Setup Task Even if It is Already Validated](#58114-force-execution-of-a-setup-task-even-if-it-is-already-validated)
			* [5.8.1.15 Continue Executing Subsequent Setup Tasks Even if One Fails](#58115-continue-executing-subsequent-setup-tasks-even-if-one-fails)
			* [5.8.1.16 Uninstall](#58116-uninstall)
			* [5.8.1.17 Help](#58117-help)
		* [5.8.2 Trust Agent](#582-trust-agent)
			* [5.8.2.1 Start](#5821-start)
			* [5.8.2.2 Stop](#5822-stop)
			* [5.8.2.3 Restart](#5823-restart)
			* [5.8.2.4 Status](#5824-status)
			* [5.8.2.5 Version](#5825-version)
			* [5.8.2.6 Authorize](#5826-authorize)
			* [5.8.2.7 Setup](#5827-setup)
			* [5.8.2.8 Uninstall](#5828-uninstall)
			* [5.8.2.9 Help](#5829-help)
	* [5.9 Installation and Configuration Options](#59-installation-and-configuration-options)	
		* [5.9.1 Attestation Service](#591-attestation-service)
			* [5.9.1.1 Installation Options](#5911-installation-options)
			* [5.9.1.2 Configuration Options](#5912-configuration-options)
		* [5.9.2 Trust Agent - Linux](#592-trust-agent---linux)	
		* [5.9.3 Trust Agent - Windows](#593-trust-agent---windows)	
	* [5.10 Security Configuration](#510-security-configuration)	
		* [5.10.1	Attestation Service](#5101-attestation-service)
			* [5.10.1.1 Encrypting the Configuration Files](#51011-encrypting-the-configuration-files)
		* [5.10.2	Trust Agent](#5102-trust-agent)	
			* [5.10.2.1 Encrypting the Trust Agent Configuration Files](#51021-encrypting-the-trust-agent-configuration-files)
	* [5.11 High Availability Guidelines](#511-high-availability-guidelines)	
		* [5.11.1 Attestation Service](#5111-attestation-service)
			* [5.11.1.1 Prerequisites](#51111-prerequisites)
			* [5.11.1.2 Deployment Instructions](#51112-deployment-instructions)
			* [5.11.1.3 Failover](#51113-failover)
* [6.0 Uninstallation](#60-uninstallation)	
	* [6.1 Attestation Service](#61-attestation-service)	
	* [6.2 Trust Agent](#62-trust-agent)	
		* [6.2.1 Uninstalling the Linux Trust Agent](#621-uninstalling-the-linux-trust-agent)	
		* [6.2.2 Uninstalling the Windows Trust Agent](#622-uninstalling-the-windows-trust-agent)	
* [7.0 Troubleshooting Guide](#70-troubleshooting-guide)	
* [8.0 TXT/TPM Prerequisites and Activation](#80-txttpm-prerequisites-and-activation)	
	* [8.1 Trusted Boot Provisioning](#81-trusted-boot-provisioning)
		* [8.1.1 Linux (TPM 1.2) – Ubuntu](#811-linux-tpm-12---ubuntu)	
		* [8.1.2 Linux (TPM 1.2) –RHEL 7](#812-linux-tpm-12--rhel-7)	
		* [8.1.3 Linux (TPM 2.0) - Ubuntu](#813-linux-tpm-20---ubuntu)	
		* [8.1.4 Linux (TPM 2.0) –RHEL 7](#814-linux-tpm-20--rhel)	
		* [8.1.5 Microsoft Hyper-V 2012 Server (TPM 1.2/2.0)](#815-microsoft-hyper-v-2012-server-tpm-1220)	
		* [8.1.6 Microsoft Windows Server 2012 (TPM 1.2/2.0)](#816-microsoft-windows-server-2012-tpm-1220)	
* [9.0 Frequently Asked Questions](#90-frequently-asked-questions)	

#1.0 Introduction
Intel® Cloud Integrity Technology 2.2 (Intel® CIT) provides visibility into the cloud data center leveraging Intel processors with Intel® Trusted Execution Technology (Intel® TXT) to establish a root of trust and enable hardware/hypervisor-layer trust adn asset tag compliance management.

##1.1 Audience
This document is intended to provide guidance for installing Intel® CIT on an Ubuntu* Virtual Machine (VM) and is intended for technical personnel who are proficient in the following:

* One or more of the following hypervisors and their corresponding management stacks: 
    - VMware* vSphere
    - Citrix* Xen
    - Kernel-based Virtual Machine (KVM)
    - Hyper-V 2012

##1.2 Overview
Intel® Cloud Integrity Technology leverages Intel® TXT to provide a root of trust in the data center, enabling software-controlled visibility and policy enforcement of hardware-secured asset tags and launch-time measurements of the BIOS, Operating System (OS), and hypervisor. The trust and asset tag attestation information can then be used to provide workload verification, remediation, reporting, and compliance in both public and private cloud environments.

##1.3 The Chain of Trust
The *Chain of Trust* begins with Intel® TXT, which acts as an unchanging hardware measurement agent, referred to as a hardware *Root of Trust*. By using Intel® TXT to measure software that in turn measures other software, a chain of trust can be established, where each step of the boot process measures the next step.

Intel® Cloud Integrity Technology 2.2 extends the concept of the “chain of trust” using a remote Attestation Service to verify the measured server components against previously-stored known-good measurements, while previous incarnations were only capable of measuring the BIOS, OS kernel, and hypervisor components.

##1.4 Deployment Scenarios 
**Figure 1** shows deployment scenarios for environments consisting of ESXi, Citrix XenServer, and Trust Agent servers. Depending on the individual deployment strategy, different deployment scenarios can also be considered.

![](https://01.org/sites/default/files/users/u29489/deployment.png)

**Figure 1. Deployment Scenarios**

##1.5 Workflow
**Figure 2** shows the high-level procedure required to configure host attestation using Intel® CIT.

![](https://01.org/sites/default/files/users/u29489/workflow.jpg)

**Figure 2. Host Attestation Configuration**

**Basic Workflow Steps:**

1.	Configure the Intel® CIT Attestation Server and its associated database.
2.	Register and approve any required users with appropriate roles.
3.	Install the Trust Agent on any Linux or Microsoft Windows hosts (not required for Citrix Xen or VMware environments).
4.	Create BIOS and Virtual Machine Manager (VMM) Measured Launch Environments (MLEs) imported from known-good hosts to use as a basis for trust attestation.

	>**Note:** This needs to be performed once per MLE, and should not be repeated unless a new BIOS or OS/VMM update requires the creation of a new MLE.

5.	Register hosts for attestation.
6.	Verify host trust status.

#2.0 Intel® Cloud Integrity Technology Components
This section describes the various Intel® Cloud Integrity Technology components.

##2.1 Attestation Server
The Attestation Server component of Intel® CIT performs remote attestation of physical servers, comparing Intel® TXT measurements of BIOS, OS, Asset Tag, and other components against a database of *known-good* values. The attested trust status of each server is used to make policy decisions for workload placement.

As a server boots, Intel® TXT begins extending measurements to a *Trusted Platform Module* (TPM). Each chain of trust component is measured, and these measurements are remotely verified using the Attestation Server.

Known-good measurements for each of these components can be directly imported from a sample server.

Each server to be attested is registered with the Attestation Server. This process includes setting the expected values for future attestations, and the generation of the *Attestation Identity Key* (AIK). The AIK is an asymmetric key pair generated by the host's TPM for the purpose of cryptographically securing attestation quotes for transmission to the Attestation Server.

##2.2 Trust Agent
The Trust Agent resides on physical servers and enables remote attestation capabilities. The Agent maintains ownership of the server's TPM, allowing secure attestation quotes to be sent to the Attestation Service.

The Trust Agent is supported for Microsoft Windows Server, Ubuntu and Red Hat Enterprise Linux (RHEL). The Trust Agent is unnecessary for VMware or Citrix Xen deployments.
 
#3.0 Intel® Cloud Integrity Technology Setup
This section describes the installation and configuration steps for each component of the Intel® CIT architecture.

##3.1 Preparing the Build Environment
The following procedures were tested on an Ubuntu 14.04 host. Update your proxy settings if it is required.

###3.1.1 Installing the Required Packages
To install the required packages, execute the following commands:

	# cd /root

	# apt-get update

	# apt-get install ssh ant makeself git make gcc g++ openssl libssl-dev unzip nsis zip -y

###3.1.2 Installing the Java Development Kit (JDK)
To install the JDK, follow these steps:

1. Get the JDK from the following URL:
        
       	http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html#jdk-7u51-oth-JPR

2. Download the `jdk-7u51-linux-x64.tar.gz` file.
3. Systems usually come with a default Java. You must update at least the ones used by CIT compilation. Run the following commands to set it up correctly on the system:

		# mv jdk-7u51-linux-x64.tar.gz jdk-1.7.0_51-linux-x64.tar.gz

		# gzip -dc jdk-1.7.0_51-linux-x64.tar.gz | tar xf -

		# mv jdk1.7.0_51 /usr/lib/jvm #Create the jvm directory if it doesn’t exist already

		# cd /etc/alternatives/

		# ln -s /usr/lib/jvm/jdk1.7.0_51/bin/java

		# ln -s /usr/lib/jvm/jdk1.7.0_51/bin/javac

		# cd /usr/bin/

		# ln -s /etc/alternatives/java

		# ln -s /etc/alternatives/javac

###3.1.3 Installing Apache Maven 3.3.3
To install Apache Maven 3.3.3, follow these steps:

1. Download the binary from repository with the following command:
        
        # wget http://archive.apache.org/dist/maven/maven-3/3.3.1/binaries/apache-maven-3.3.1-bin.zip

2. Unzip the file.

        # unzip apache-maven-3.3.1-bin.zip

3. Move the application directory to `/usr/local`.

        # mv apache-maven-3.3.1 /usr/local
 
###3.1.4 Editing *setting.xml*
If you need proxy settings, do so in the `/usr/local/apache-maven-3.3.1/conf/settings.xml` file. It is located in the conf directory of your maven app directory:

    <proxy>
        <id>YourProxyId</id>
        <active>true</active>
        <protocol>http</protocol>
        <host>YourProxyIP</host>
        <port>YourProxyPort</port>
    </proxy>

###3.1.5 Modifying Environment Files
To modify the environment files, follow these steps:

1. Add environment variables to `~/.bashrc`.

        JAVA_HOME=/usr/lib/jvm/jdk1.7.0_51 
        export JAVA_HOME PATH=$PATH:$JAVA_HOME
        export M2_HOME=/usr/local/apache-maven-3.3.1 
        export M2=$M2_HOME/bin
        export MAVEN_OPTS="-Xmx1024m -XX:MaxPermSize=1024m" PATH=$PATH:$M2

2. Restart your session so the environment variables are loaded correctly.
3. Once you login again, verify maven installation:

		mvn -version

##3.2 Intel® CIT Source Code
###3.2.1 Downloading the Source Code
The source code must be downloaded at `/root`. When you clone, the default branch is master. Use this if the latest published code is required.

	# cd /root

	# git clone https://github.com/opencit/opencit-external-artifacts/

	# git clone https://github.com/opencit/opencit-util/

	# git clone https://github.com/opencit/opencit-contrib/

	# git clone https://github.com/opencit/opencit/

###3.2.2 Building the Source Code
The source code must be built in the following order:

1. External Artifacts `opencit-external-artifacts`
2. Util Project `opencit-util`
3. TPM Patched Tools `opencit-contrib`
4. Open CIT `opencit`

>**Note:** External Artifacts requires steps to build see [Section 3.3.1](#331-prerequisites). You can also see the `Readme.md` file for more information on how to build this project.

To build the source code, follow these steps:

1. Run ant to build each project.
        
        # cd /root/opencit-external-artifacts
        # git checkout release-cit-2.2
        # ant
        # cd ..
        # cd /root/opencit-util
        # git checkout release-cit-2.2
        # ant
        # cd ..
        # cd /root/opencit-contrib
        # git checkout release-cit-2.2
        # ant
        # cd ..
        # cd /root/opencit
        # git checkout release-cit-2.2
        # ant
2. Verify that all 3 builds are successful.

	> **Note:** The openCIT APIs are documented in a Javadoc, which is generated automatically at `/root/opencit/integration/mtwilson-client-java7/target/mtwilson-client-java7-2.2-SNAPSHOT-javadoc.zip` when you run `ant` to build the code. Or can be generated separated by running `ant Javadoc`.

##3.3 Building External Artifacts
The Open CIT external artifacts project provides has several external dependencies required to successfully build Open CIT.

###3.3.1 Prerequisites
To build this project, you must download a couple of artifacts and place them in specific directories so we can help you install to your local maven repo.

1. After you clone the project, **cd** to the root directory of external artifacts.

        # cd opencit-external-artifacts
        # git checkout release-cit-2.2
2. Download each artifact and prepare them to build the `opencit-external-artifacts` project.

**Monit**

Execute the following commands:

	# wget https://mmonit.com/monit/dist/monit-5.5.tar.gz
	# mv monit-5.5.tar.gz monit/monit-5.5-linux-src.tgz

**Tomcat**

Execute the following commands:

	# wget https://archive.apache.org/dist/tomcat/tomcat-7/v7.0.34/bin/apache-tomcat-7.0.34.tar.gz
	# mv apache-tomcat-7.0.34.tar.gz apache-tomcat/apache-tomcat-7.0.34.tar.gz

**Glassfish**

Execute the following commands:

	# wget http://download.java.net/glassfish/4.0/release/glassfish-4.0.zip
	# mv glassfish-4.0.zip glassfish/glassfish-4.0.zip

**vijava**

Execute the following commands:

	# wget https://sourceforge.net/projects/vijava/files/vijava/VI%20Java%20API%205.5%20Beta/vijava55b20130927.zip
	# unzip vijava55b20130927.zip
	# mv vijava55b20130927.jar vijava/vijava-5.5.jar

**JDK**

1. Use the JDK downloaded in [Section 3.1.2](#312-installing-the-java-development-kit-jdk) . If you do not have it, you can download it from:

        http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html#jdk-7u51-oth-JPR

2. Download the `jdk-7u51-linux-x64.tar.gz` file.
3. Once you have the file, place it in the `jdk` directory of the `opencit-external-artifacts` project
        
        # mv jdk-7u51-linux-x64.tar.gz jdk/jdk-1.7.0_51-linux-x64.tar.gz

4. Now clean up.

        # rm -rf *.zip
        # rm -rf *.jar
		# rm -rf XenServer-SDK

**TPM Tools**
Execute the following commands:

	# wget https://sourceforge.net/projects/trousers/files/tpm-tools/1.3.8/tpm-tools-1.3.8.tar.gz
	# mv tpm-tools-1.3.8.tar.gz tpm-tools/tpm-tools-1.3.8.tar.gz


###3.3.2 Build
Build using:

	# ant

###3.3.3 Binary Locations
Once the project is built some binaries will be generated, below are the paths where you can locate them.

**Attestation Server Binary:**

`/root/opencit/installers/mtwilson-server/target/mtwilson-server-2.2-SNAPSHOT-jdk_glassfish_monit.bin`

**Trust Agent Binary:**

`/root/opencit/installers/mtwilson-trustagent/target/mtwilson-trustagent-2.2-SNAPSHOT.bin`

**Windows Trust Agent Binary:**

`/root/opencit/packages/trustagent-windows-installer/target/mtwilson-trustagent-windows-installer-2.2-SNAPSHOT.exe`

**TPM Patched Tools Binary:**

`/root/opencit-contrib/cit-patched-tpm-tools/target`

##3.4 Installing the Attestation Server
The Intel® CIT Attestation Server can be run as a VM or as a bare-metal server.

###3.4.1 Package Dependencies
The Intel® CIT Attestation Service requires the following packages:

* Monit (optional)
* Logback (optional)
* Apache Tomcat
* Java 7u51 JDK
* OpenSSL
* Postgres client and server 9.3
* Unzip

If they are not already installed, the Attestation Service installer attempts to install these packages automatically using the package manager. Automatic installation requires access to package repositories, which may require an Internet connection. If the packages are to be installed from the package repository, be sure to update your repository package lists before installation.

###3.4.2 Supported Operating Systems

* Ubuntu 14.04

###3.4.3 Recommended Hardware

* 2 vCPUs
* RAM: 4 GB Recommended; 2 GB Minimum
* 2 GB free space to install the Attestation Server services. Additional free space may be needed if the Attestation Server database is located on the same disk (database space requirement is dependent on the number of managed servers and the frequency with which they are attested).
* One network interface with network access to all managed servers.
* (Optional) One network interface for Asset Tag provisioning (only required for “pull” tag provisioning; required to provision Asset Tags to VMware ESXi servers).

###3.4.4 Installation
To install the Attestation Service, follow these steps:

1. Copy the Attestation Service installation binary to the `/root/` directory.
2. Create the `mtwilson.env` installation answer file for an unattended installation.

	A sample minimal `mtwilson.env` file is provided next. For all configuration options and their descriptions, refer to [Section 5.1](#51-pcr-definitions).

        export INSTALL_PKGS="java logrotate tomcat postgres privacyca monit SERVICES PORTALS"
        export MTWILSON_SERVER=10.219.35.146
        export MTWILSON_API_BASEURL="https://${MTWILSON_SERVER}:8443/mtwilson/v1"
        export WEBSERVER_VENDOR=tomcat
        export DATABASE_VENDOR=postgres
        export DATABASE_PORTNUM=5432
        export MC_FIRST_USERNAME=admin
        export MC_FIRST_PASSWORD=password
        export TOMCAT_ADMIN_USERNAME=tomcatadmin
        export TOMCAT_ADMIN_PASSWORD=setininstall
        export PRIVACYCA_DOWNLOAD_USERNAME=pcaadmin
        export PRIVACYCA_DOWNLOAD_PASSWORD=password
   		######################################################################################################################
        export MTWILSON_TLS_POLICY_ALLOW="certificate,certificate-digest,public-key,public-key- digest,TRUST_FIRST_CERTIFICATE"
        export MTWILSON_DEFAULT_TLS_POLICY_ID="TRUST_FIRST_CERTIFICATE"
        ######################################################################################################################
        export LOG_ROTATION_PERIOD=daily
        export LOG_COMPRESS=compress
        export LOG_DELAYCOMPRESS=delaycompress
        export LOG_COPYTRUNCATE=copytruncate
        export LOG_SIZE=100M
        export LOG_OLD=7
        ######################################################################################################################
        export JAVA_REQUIRED_VERSION=1.7.0_51
        export MTWILSON_API_SSL_VERIFY_HOSTNAME=false
        export DATABASE_HOSTNAME=127.0.0.1
        export DATABASE_SCHEMA=mw_as
        export DATABASE_USERNAME=root
        export DATABASE_PASSWORD=password
        ######################################################################################################################
        export POSTGRES_REQUIRED_VERSION=9.3
        export POSTGRES_HOSTNAME=${DATABASE_HOSTNAME}
        export POSTGRES_PORTNUM=${DATABASE_PORTNUM}
        export POSTGRES_DATABASE=${DATABASE_SCHEMA}
        export POSTGRES_USERNAME=${DATABASE_USERNAME}
        export POSTGRES_PASSWORD=${DATABASE_PASSWORD}
        export ADD_POSTGRESQL_REPO=yes
        export POSTGRESQL_KEEP_PGPASS=true
        ######################################################################################################################
        export TOMCAT_REQUIRED_VERSION=7.0
        export TOMCAT_CREATE_SSL_CERT=yes
        export TOMCAT_SSL_CERT_CN=${MTWILSON_SERVER},127.0.0.1,192.168.1.59
        export PRIVACYCA_SERVER=${MTWILSON_SERVER}
        export INSTALLED_MARKER_FILE=/var/opt/intel/.mtwilsonInstalled
    


3. Execute the installer binary.
When the installation completes, the Attestation Service is running. If the web portal component was installed (recommended), the portal UI is now accessible at the following URL:

    https://<Attestation_Server_IP_Address>:8443/mtwilson-portal/index.html

The services can also be verified by running `mtwilson status` from the Attestation Service command line.

##3.5 Installing the Trust Agent
Installation of the Intel® CIT Trust Agent differs for Linux and Windows hosts.

###3.5.1 Installing the Trust Agent - Linux (TPM 1.2)
####3.5.1.1 Package Dependencies
The Intel® CIT Linux Trust Agent requires the following packages:

* tboot
* trousers
* patched-tpm-tools

####3.5.1.2	Supported Operating Systems
The Intel® CIT Linux Trust Agent for TPM 1.2 supports the following operating systems:

* Ubuntu 14.04
* Red Hat Enterprise Linux 7.2

####3.5.1.3 Prerequisites
The following must be completed before installing the Trust Agent:

* Supported server hardware including an Intel® Xeon® processor with Intel® Trusted Execution Technology activated in the system BIOS.
* Trusted Platform Module (TPM 1.2) installed and activated in the system BIOS, with cleared ownership status.
* System must be booted to a tboot 1 or higher boot option with Trousers and the Intel® CIT patched version of the TPM Tools package installed (for Trusted Boot provisioning steps, refer to [Section 8.1](#81-trusted-boot-provisioning)).
* Intel-provided `patched-tpm-tools` package must be installed (for Trusted Boot provisioning steps, refer to [Section 8.1](#81-trusted-boot-provisioning)).
* Intel® CIT Attestation Service server installed and active.

####3.5.1.4 Installation
To install the Intel® CIT Linux Trust Agent:

1. Make sure TCP port 1443 is not blocked by firewall.

	**RHEL:**

		# iptables -I INPUT 1 -p tcp --dport 1443 -j ACCEPT

	**Ubuntu:**
	
		# ufw allow 1443
		

	>**Note:** Make sure port 1443 is open after each reboot. Make this permanent by changing the firewall settings.

2. Create the `trustagent.env` answer file in the `/root/` directory (for configuration options, see [Section 5.9.2](#592-trust-agent---linux)).

        MTWILSON_API_URL=https://<Attestation Service IP or Hostname>:8443/mtwilson/v2 
        MTWILSON_API_USERNAME=<Attestation Service PrivacyCA username> 
        MTWILSON_API_PASSWORD=<Attestation Service PrivacyCA password>
        MTWILSON_TLS_CERT_SHA256=<SHA256 of Attestation Service TLS Certificate> 
        REGISTER_TPM_PASSWORD=y
        TRUSTAGENT_LOGIN_REGISTER=true

    >**Note:** The `MTWILSON_API_USERNAME` and password required by the Trust Agent can be satisfied by the `PRIVACYCA_DOWNLOAD_USERNAME` user created during the installation of the Attestation Service.

3. Copy the Trust Agent installer binary to the `/root/ `directory, and give it execution rights.

4. Execute the Trust Agent installer, and wait for the installation to complete. 

		# ./mtwilson-trustagent-2.2-SNAPSHOT.bin

5.	When the installer completes, verify Trust Agent status.

		# tagent status
  		Trust agent is running

###3.5.2 Installing the Trust Agent - Linux (TPM 2.0)
####3.5.2.1 Package Dependencies
The Intel® CIT Linux Trust Agent for requires the following packages:

* TSS 2 packages
* openssl
* make
* gcc
The trousers and tpm2-tools are installed with the Trust Agent installer. Do not download these from the distro. Automatic installation requires access to package repositories, which may require an Internet connection.

####3.5.2.2 Supported Operating Systems
The Intel® CIT Linux Trust Agent for TPM 2.0 supports the following operating systems:

* Ubuntu 16.04 LTS
* Red Hat Enterprise Linux 7.2

####3.5.2.3 Prerequisites
The following must be completed before installing the Trust Agent:

* Supported server hardware including an Intel® Xeon® processor with Intel® Trusted Execution Technology activated in the system BIOS.
* Trusted Platform Module (TPM 2.0) installed and activated in the system BIOS, with cleared ownership status.
* Intel-provided tboot_1.9.4 or higher with TPM 2.0 driver already enabled. (For Trusted Boot provisioning steps, refer to [Section 8.1.3](#813-linux-tpm-20---ubuntu)).
* Intel® CIT Attestation Service server installed and active.

####3.5.2.4 Installation
To install the Intel® CIT Linux Trust Agent:

1. Create the `trustagent.env` answer file in the `/root/` directory (for configuration options, see [Section 5.9.2](#592-trust-agent---linux)).

        MTWILSON_API_URL=https://<Attestation Service IP or Hostname>:8443/mtwilson/v2 
        MTWILSON_API_USERNAME=<Attestation Service PrivacyCA username> 
        MTWILSON_API_PASSWORD=<Attestation Service PrivacyCA password> 
        MTWILSON_TLS_CERT_SHA256=<SHA256 of Attestation Service TLS Certificate> 
        REGISTER_TPM_PASSWORD=y
        TRUSTAGENT_LOGIN_REGISTER=true

    >**Note:**	The `MTWILSON_API_USERNAME` and password required by the Trust Agent can be satisfied by the `PRIVACYCA_DOWNLOAD_USERNAME` user created during the installation of the Attestation Service.
 
2. Copy the Trust Agent installer binary to the `/root/ `directory.
3. Execute the Trust Agent installer, and wait for the installation to complete. 

When the installer completes, the Trust Agent will be running.

###3.5.3 Installing the Trust Agent - Windows (TPM 1.2/2.0)

####3.5.3.1 Package Dependencies
The Intel® CIT Windows Trust Agent has the following software dependencies:

* Microsoft Visual C++ Redistributable
* Java JDK 7u51

If these are not already installed, the Trust Agent installer attempts to install them, which may require an Internet connection.

####3.5.3.2 Supported Operating Systems
The Intel® CIT Windows Trust Agent supports the following operating systems:

* Microsoft Windows Server 2012
* Microsoft Hyper-V 2012

####3.5.3.3 Prerequisites
The following must be completed before installing the Trust Agent:

* Supported server hardware including an Intel® Xeon® processor with Intel® Trusted Execution Technology activated in the system BIOS.
* Trusted Platform Module installed and activated in the system BIOS, with cleared ownership status.
* Intel® CIT Attestation Service server installed and active.

####3.5.3.4 Installation
To install the Intel® CIT Windows Trust Agent:

1. Execute the Trust Agent Windows installer.
2. Copy the configuration settings as showed below, and enter the appropriate values: 

        MTWILSON_API_URL=https://<Attestation Service IP or Hostname>:8443/mtwilson/v2 
        MTWILSON_API_USERNAME=<Attestation Service PrivacyCA username> 
        MTWILSON_API_PASSWORD=<Attestation Service PrivacyCA password> 
        MTWILSON_TLS_CERT_SHA256=<SHA256 of Attestation Service TLS Certificate> 
        REGISTER_TPM_PASSWORD=y
        TRUSTAGENT_LOGIN_REGISTER=true

    >**Note:** The `MTWILSON_API_USERNAME` and password required by the Trust Agent can be satisfied by the `PRIVACYCA_DOWNLOAD_USERNAME` user created during the installation of the Attestation Service.

3. Copy the configuration settings, and paste them into the Trust Agent installer window

 ![](https://01.org/sites/default/files/users/u29489/ta_setup.png)

4. Click **Install** to install the Trust Agent.

When the installation completes, the Trust Agent will be running in the background.

#4.0	Getting Started
##4.1	Portal Overview
The Intel® CIT Attestation Server web portal is made up of several tabs:

* **Trust** — This tab contains functions related to trust assertion. The Trust Dashboard is the home page for the web portal, and lists the trust status of all hosts currently registered in the Intel® CIT attestation database. Other functions include the Bulk Refresh tool that enables the trust status of multiple hosts to be refreshed simultaneously along with the Reports tool that contains a history of trust refreshes done on all registered hosts.
* **Host Management** — This tab contains functions related to registering, editing, and deleting hosts in the Intel® CIT Attestation Server. The Import tool allows for the automated registration of one or more hosts from a text file or a vCenter cluster. Note that whitelist MLEs must already exist before hosts can be added. The Add Host and Edit Host tools enable hosts to be manually, individually added or edited (for example, the Edit Host tool allows the MLEs used for trust attestation of a particular host to be changed in the event of a BIOS update). The View Host tool displays a list of all registered hosts and their relevant details, including MLE names, connection strings, and so on.
* **Whitelist** — This tab contains functions relating to MLE management. The Import from Trusted Host tool enables MLEs to be automatically imported from a known-good host. Note that the MLE values are taken from the known-good host and stored in the database for attestation. The known-good host does not need to actually be registered for trust attestation, and if its own module/PCR values change and no longer matches the imported MLEs, it is flagged as un-trusted). Other tools include the Edit MLE, Edit OS, and Edit OEM tools, which allow MLEs, operating systems, and OEMs to be deleted and altered. Note that an OEM, OS, or MLE can only be deleted if no currently-registered hosts are using them.
* **Asset Tag Management** — This tab contains functions surrounding creating and deploying asset tags. Functions include creating key/value pairs, creating selections of key/value pairs, and deploying selections to target hosts registered in the Intel® CIT Attestation Server.
* **Administration** — This tab contains functions related to the administration of user accounts, the Intel® CIT Attestation Server certificates, and TLS policy management. Functions include viewing all user requests, approving users (and defining their roles), deleting users, extending the expiration of user accounts, creating/editing shared TLS policies, and downloading the various certificates used by Intel® CIT.

These tabs and their included functions are described in detail in the sections that follow. The portal URL is:

        https://<Attestation_Server_IP_Address>:8443/mtwilson-portal

![](https://01.org/sites/default/files/users/u29489/cit-login-screen.jpg)

**Figure 3. Intel® Cloud Integrity Technology Login Screen**

##4.2 Whitelist
A *whitelist* consists of a series of PCR measurements that are considered to be known-good values for various host platforms. These values are then used as the basis of comparison for trust attestation.
Before a host can be registered, valid MLE values must already exist for the host's BIOS and VMM. Once these known-good values are created, they remain unchanged unless overwritten or deleted by user action (such as they are not specifically tied to any specific host after creation).

See [Section 5.1](#51-pcr-definitions) for details on the behavior of the Platform Configuration Registers (PCRs) that make up the MLEs and whitelist management.

###4.2.1 Importing Whitelist MLEs
MLEs are imported directly from known-good hosts. This process also sets the attestation policy. When a PCR is auto-selected while creating an MLE, the attestation policy is also being set to attest against that PCR. While specific PCR values can be overwritten by re-importing the same MLE, this policy setting can only be changed by deleting the MLE entirely and then re-creating it. Similarly, a PCR cannot be removed from an MLE simply be overwriting it with the PCR de-selected; the MLE must be deleted and re-created without the undesired PCR selected.

###4.2.2 Importing Whitelist MLE Values from a Windows Trust Agent Host
To import whitelist MLEs from an existing server:

1. Browse to the Attestation Server URL, log on, and select **Whitelist > Import from Trusted Host**.

    ![](https://01.org/sites/default/files/users/u29489/import-from-trusted-host.jpg)

    The **Import Whitelist from Trusted Host** screen displays.

    ![](https://01.org/sites/default/files/users/u29489/host-type.png)

2. Select the **Host Type** as **Windows**.
3. To configure the whitelist for BIOS/VMM on the host, select the **BIOS** and **Hypervisor (VMM)**
check boxes.
4. The Attestation Server automatically selects PCR 0, 13 and 14. Other PCRs can be optionally selected.

    >**Note:** Refer to [Section 5.3](#53-whitelisting-guidelines), **“Whitelisting Guidelines”** for an explanation of different whitelist types and PCR behaviors.

5. Enter the IP Address or DNS name of the host to be added to the whitelist.
6. Enter **1443** in the **Port #** field.
7. Select an existing shared **TLS Policy**, or create a new host-specific TLS policy for use with this host (for details, refer to [Section 5.5](#55-tls-policy-overview), **“TLS Policy Overview”**).
8. Check the box in the **Register Host** field to register this host after the whitelist MLE values are imported. Otherwise, leave unchecked.
9. Check the box in the **Overwrite Whitelist** field to overwrite an existing MLE for the same BIOS version and OS/hypervisor combination. Otherwise, leave unchecked.
10. Click **Import Whitelist** to import the MLE values from the designated host.
 
###4.2.3 Importing Whitelist MLE Values from a KVM or Xen Trust Agent Host
To import whitelist MLEs from an existing server:

1. Browse to the Attestation Server URL, log on, and select **Whitelist > Import from Trusted Host**.

    ![](https://01.org/sites/default/files/users/u29489/trust-dashboard.jpg)

    The **Import Whitelist** from Trusted Host screen displays.

    ![](https://01.org/sites/default/files/users/u29489/kvm.png)

2. Select the **Host Type** as **KVM** or **Xen**.
3. To configure the whitelist for BIOS/VMM on the host, select the **BIOS** and **Hypervisor (VMM)**
check boxes.
4. The Attestation Server automatically selects PCR 0, 17and 18 for Linux hosts. Other PCRs can be optionally selected.

    >**Note:** All default selections are different.

    >**Note:** Refer to [Section 5.3](#53-whitelisting-guidelines),“Whitelisting Guidelines” for an explanation of different whitelist types and PCR behaviors.

5. Enter the IP Address or DNS name of the host to be added to the whitelist.
6. Enter **1443** in the **Port #** field.
7. Select an existing shared **TLS Policy**, or create a new host-specific TLS policy for use with this host (for details, refer to [Section 5.5](#55-tls-policy-overview), “TLS Policy Overview”**).
8. Check the box in the **Register Host** field to register this host after the whitelist MLE values are imported. Otherwise, leave unchecked.
9. Check the box in the **Overwrite Whitelist** field to overwrite an existing MLE for the same BIOS version and OS/hypervisor combination. Otherwise, leave unchecked.

    >**Note:** See [Section 5.4](#54-mle-administration) for details on MLE management.

10. Click **Import Whitelist** to import the MLE values from the designated host.

###4.2.4 Importing Whitelist MLE Values from a Citrix Xen Trust Agent Host
To import whitelist MLEs from an existing server:

1. Browse to the Attestation Server URL, log on, and select **Whitelist > Import from Trusted Host**.

    ![](https://01.org/sites/default/files/users/u29489/trust-dashboard-2.jpg)

    The **Import Whitelist from Trusted Host** screen displays.

    ![](https://01.org/sites/default/files/users/u29489/citrix-xen.png)

2. Select the **Host Type** as **Citrix XenServer**.
3. To configure the whitelist for BIOS/VMM on the host, select the **BIOS** and **Hypervisor (VMM)**
check boxes.
4. The Attestation Server automatically selects PCR 0, 17, and 18 for Citrix hosts. Other PCRs can be optionally selected.

    >**Note:** All default selections are different.

    >**Note:** Refer to [Section 5.3](#53-whitelisting-guidelines), **“Whitelisting Guidelines”** for an explanation of different whitelist types and PCR behaviors.

5. Enter the IP Address or DNS name of the host to be added to the whitelist.
6. Enter **1443** in the **Port #** field.
7. Enter the username and password in the **Username** and **Password** fields, respectively.
8. Select an existing shared **TLS Policy**, or create a new host-specific TLS policy for use with this host (for details, refer to [Section 5.5](#55-tls-policy-overview), **“TLS Policy Overview”**).
9. Check the box in the **Register Host** field to register this host after the whitelist MLE values are imported. Otherwise, leave unchecked.
10. Check the box in the **Overwrite Whitelist** field to overwrite an existing MLE for the same BIOS version and OS/hypervisor combination. Otherwise, leave unchecked.

    >**Note:** See [Section 5.4](#54-mle-administration) for details on MLE management.

11. Click **Import Whitelist** to import the MLE values from the designated host.

###4.2.5 Importing Whitelist MLE Values from an ESXi Host
To import whitelist MLEs from an existing server:

1. Browse to the Attestation Server URL, log on, and select **Whitelist > Import from Trusted Host**.

    ![](https://01.org/sites/default/files/users/u29489/trust-dashboard-2.jpg)

    The **Import Whitelist from Trusted Host** screen displays.

    ![](https://01.org/sites/default/files/users/u29489/vmware.png)

2. Select the **Host Type** as **VMware ESXi**.
3. To configure the whitelist for BIOS/VMM on the host, select the **BIOS** and **Hypervisor (VMM)**
check boxes.
4.	The Attestation Server automatically selects PCR 0, 17, 18, 19 and 20. Other PCRs can be optionally selected. Other PCRs can be optionally selected.

    >**Note:** All default selections are different.

    >**Note:** Refer to [Section 5.3](#53-whitelisting-guidelines), **“Whitelisting Guidelines”** for an explanation of different whitelist types and PCR behaviors.

5. In the **Whitelist Host** field, enter the name of a good known host as it appears in vCenter in the
*Good Known Host* field.

    >**Note:** The name can be the host's DNS name or IP Address but must match what is shown in vCenter.

6. In the **vCenter Server** field, enter the IP Address or host name of the vCenter server.
7. Enter the **Login ID** and **Password** for an account with administrator rights to the vCenter.
8. Select an existing shared **TLS Policy**, or create a new host-specific TLS policy for use with this host (for details, refer to [Section 5.5](#55-tls-policy-overview), **“TLS Policy Overview”**).
9. Check the box in the **Register Host** field to register this host after the whitelist MLE values are imported. Otherwise, leave unchecked.
10. Check the box in the **Overwrite Whitelist** field to overwrite an existing MLE for the same BIOS version and OS/hypervisor combination. Otherwise, leave unchecked.

    >**Note:** See [Section 5.4](#54-mle-administration) for details on MLE management.

11. Click **Import Whitelist** to import the MLE values from the designated host.

###4.2.6 Edit/View MLE
This tool enables specific MLEs to be managed and deleted. 

Select **Whitelist > Edit MLE**.

The default view shows all MLEs (both BIOS and VMM) currently in the Intel® CIT Attestation Server database.

![](https://01.org/sites/default/files/users/u29489/edit-measured-launch.jpg)

To view the details for a specific MLE, click the BIOS or VMM MLE Name hyperlink.

The MLE details are listed for the specific MLE Type. The Required Manifest section displays the PCRs used for attestation. The **Show Manifest** button displays the manifest data (i.e. Digest Value, Event Name, etc.) for the Component stored in the MLE.

>**Note:** Only the Description field can be modified.

![](https://01.org/sites/default/files/users/u29489/new-measured.png)

###4.2.7 Edit OS
Select **Whitelist > Edit OS**.

OS records are created automatically when MLEs are imported.

![](https://01.org/sites/default/files/users/u29489/os-hypervisor-combination.png)

Using the **Edit** icon to edit an OS only allows the **Description** field to be populated or changed. An OS can only be deleted using the trash can icon if no MLEs are currently configured to use the OS.

###4.2.8 Edit OEM
Select **Whitelist > Edit OEM**.

OEM records are created automatically when MLEs are imported.

![](https://01.org/sites/default/files/users/u29489/oem-edit-delete-values.png)

Editing an OEM only enables the **Description** field to be populated or changed. An OEM can only be deleted if no MLEs are currently configured to use the OS.

##4.3 Host Management

###4.3.1 Importing Hosts
Host registration can be performed using a flat (text) file, or by importing hosts from a VMWare vCenter cluster.

To use the flat file method, provide a plain text file (*.txt* format) containing a list of hosts to be registered in the following format(s), either IP Address or hostname can be used.

**For Open Source and Windows hosts:**

	intel|myTrustAgent|https://MyTrustAgent:1443 
	microsoft|mywindowshost|https://<hostname>:1443

**For VMWare hosts:**
      
vmware|Host_Name|Vmware_Connection_String<sup>1<sup> 

For example:

	vmware|myVmwareHost|https://192.168.1.1:443/sdk;Username;Password.

**For Citrix Xen:**

citrix|Host_Name|Citrix_Connection_String<sup>1</sup>

For example:

	citrix|myCitrixHost|https://<hostname>:443/; Username;Password.

>1. The connection string must be a valid URL. Note that the / after the port number is required.

Specific examples for both flat file and vCenter cluster registrations are described in the sections that follow.

In each case, each host to be registered has drop-down selections for the BIOS and VMM MLEs to be used. These selections correspond to the MLEs that have been created using the whitelist tools. Note that only created MLE types are selectable (for example, if only an OEM MLE has been created, the Global selection does not appear in the list). Intel recommends using the OEM MLE for both BIOS and VMM selections unless a specific business requirement indicates otherwise.

An appropriate BIOS and VMM MLE must exist for each host prior to registration. For instance, to register a host that has a BIOS version X, a BIOS MLE for BIOS version X must already exist. If appropriate MLEs do not exist, an error message is generated indicating that the missing VMM/OS/ BIOS/version information was not found.

A shared TLS policy must be selected for use with all hosts listed. To register hosts with host-specific TLS policies, the individual host registration function (**Host Management > Add Host**) must be used. For additional details on TLS policies, refer to [Section 5.5](#55-tls-policy-overview), **“TLS Policy Overview”**.

###4.3.2 Registering Hosts Using a Flat File

1. Select **Host Management > Import…**

    ![](https://01.org/sites/default/files/users/u29489/host-registration.jpg)

2. Open a text file and enter the host information in the format previously described.
3. The **Flat File** option is selected by default. Click **Browse** and then go to the location of the text file created in the previous step.
4. Select a shared TLS policy for use with all hosts listed in the flat file. For more information on TLS policies, refer to the [Section 4.3.11.5](#43115-tls-policy-management), **“TLS Policy Management”**.
5. Click **Retrieve Hosts** to import the list of hosts and their connection details from the flat file. By default all hosts are selected.
6. Click **Register Host** to register the selected hosts.

    >**Note:** For each host, there is a drop-down selection for the BIOS and VMM MLEs to be used for this specific host (OEM, Global, or Host). The selected MLE is used for attesting the host. Make the selection most appropriate for your data  center. Generally, Intel recommends using the OEM MLE type under most circumstances for both BIOS and VMM MLEs. Details on whitelist MLE management can be found in [Section 5.4](#54-mle-administration).

###4.3.3 Registering ESXi Hosts by Cluster

1. Select **Host Management > Import…**

    ![](https://01.org/sites/default/files/users/u29489/registering-esxi.jpg)

2. Select **VMware Cluster** from the drop-down list.
3. Enter the IP Address or DNS name of the vCenter server and login credentials for an account with administrator rights in vCenter server.
4. Select a shared TLS policy for use with this vCenter server. Note that all ESXi hosts share the same TLS policy used by the vCenter server they are managed by. For more information on TLS policies, refer to the [Section 4.3.11.5](#43115-tls-policy-management), **“TLS Policy Management”**.
5. Click **Retrieve Clusters**.
6. A list of all clusters in vCenter become available in the **VMware Cluster** drop-down list. Select the cluster you want to import hosts from and click **Retrieve Hosts** to import the list of hosts in that cluster from vCenter Server. By default all hosts are selected. Click **Register Host** to register the selected hosts.

    ![](https://01.org/sites/default/files/users/u29489/vmware-cluster.jpg)


    >**Note:** For each host, there is a drop-down selection for the BIOS and VMM MLEs to be used for this specific host. Only MLEs that have already been created appear in the drop-down list. For, example, if a global MLE exists but no OEM MLEs exist, the drop-down list display only a Global option). The selected MLE is used for attesting the host. Make the selection most appropriate for your data center. Generally, Intel recommends using the OEM MLE type under most circumstances for both BIOS and VMM MLEs). Details on Whitelist MLE management can be found in [Section 5.4](#54-mle-administration).

###4.3.4 Manual Host Registration
The **Add Host** tool enables hosts to be registered individually, and enables more detailed control over the MLEs used for attestation. Because the **Import** tool automatically detects the BIOS and OS-VMM versions, the manual registration tool enables any BIOS and VMM MLE (within limits, such as attempting to register a vCenter host using a Trust Agent VMM MLE does not work because the vCenter connection details are missing) to be used to attest the host. Be aware that selecting a mismatched MLE results in the host appearing as untrusted when attested. Intel generally advises using the automated **Import** tool for host registration.

1. Select **Host Management > Add Host**.

    ![](https://01.org/sites/default/files/users/u29489/registered_hosts.png)

2. Enter the hostname or IP Address for the host to be registered.
3. Select the **OEM Vendor** from the drop-down list.
4. Select the appropriate BIOS version from the drop-down list in the **BIOS Info** field.

    >**Note:** This is the BIOS MLE and is populated according to the OEM vendor selected.

5. Select the OS-VMM combination from the list in the **OS-VMM Info** field. This is the VMM MLE.
6. Select the PCR Bank. It is recommended to use the **Auto** selection.

    >**Note:** This option only applies to a host with TPM 2.0 and is ignored for a host with TPM 1.2. Since TPM 2.0 may support multiple PCR banks, this option allows the user to choose a specific PCR bank for attestation with a TPM 2.0 host.

    * For Auto-Default selection, the system chooses the strongest algorithm in the PCR banks that the host TPM supports.
    * For SHA256 selection, SHA256 PCR bank for a TPM 2.0 host is selected.
    * For SHA1 selection, SHA1 PCR bank for a TPM 2.0 host is selected.

7. Enter the connection details.
    * For vCenter, enter the hostname or IP Address of the vCenter server that manages the host, and credentials for a vCenter user with administrative rights.
    *For Citrix Xen, enter the port number (Citrix Xen uses port 443 by default) and the administrative credentials for the host.
    * For Trust Agent hosts, enter the port number for the Trust Agent and Windows (default 1443).
8. Enter a Description (optional).
9. Enter an email address (optional).
10. Select a TLS policy for use with this host (either a new host-specific policy or an existing shared policy. For more information on TLS policies, refer to the [Section 4.3.11.5](#43115-tls-policy-management), **“TLS Policy Management”**).
11. Click Add Host to register the host.

###4.3.5 Trust Dashboard
Select **Trust > Dashboard**.
The Trust Dashboard displays and refreshes the trust attestation of all hosts registered to Intel® CIT.

* Trusted hosts appear with a green icons.
* Un-trusted hosts appear as red icons.
* Hosts with no trust status (hosts with TXT disabled or PCR/Module information otherwise unavailable) appear with a blue question mark icon.
* If no Asset Tag Certificates have been created for a host, the Asset Tag Status icon appears as a blue question mark icon; after provisioning, the icon appears as green or red according to whether the Asset Tag information matches the Asset Certificate. Refer to the *Asset Tag Provisioning Guide* for details on Asset Tag functionality.
* To refresh the trust attestation of any host, click Refresh in the **Trust Status** field of the specific host.
 
###4.3.6 Trust Assertion Details
The **Trust Assertion Details** tool displays the Security Assertion Markup Language (SAML) assertion in `.xml` format.

![](https://01.org/sites/default/files/users/u29489/trust_assertion_details.jpg)

###4.3.7 Trust Report
The **Trust Report** tool displays the PCR values for the selected host, as well as the whitelisted MLE values for that host's BIOS and VMM versions.

>**Note:** Different PCRs will be reported for different operating systems.

![](https://01.org/sites/default/files/users/u29489/trust_dashboard.jpg)

![](https://01.org/sites/default/files/users/u29489/trust_report.jpg)

###4.3.8 Asset Tag Provisioning
There are two methods supported for provisioning asset tags to assets. The push method involves creating an asset certificate using the asset's UUID and a tag selection and pushing the certificate from the asset tag service to the asset. The pull method involves booting the asset itself to a provisioning image, which requests a new asset certificate from the asset tag service using a given selection.

>**Note:** Currently, the push method is only supported for Citrix XenServer with the XenServer Measured Boot supplemental pack installed, and Trust Agent hosts. The pull method is supported for Citrix Xen, VMWare ESXi, and KVM.

####4.3.8.1 Push Provisioning Method (Manual Certificate Creation)
The push method for asset tag provisioning is initiated by the asset tag management service. The administrator creates a new asset certificate and provisions the certificate to a provisioning agent running on the asset. This section describes the steps needed to create a new asset certificate and provision it to a host using the push method.

>**Note:** Because the asset must have a provisioning agent running to write the assetcertificate to the TPM, only Citrix Xen hosts with the XenServer Measured Boot supplemental pack installed, or open-source Xen or KVM hosts with the trust agent installed can currently be provisioned using the push method. ESXi hosts must be provisioned using the pull method.

**Prerequisites:**

* One or more Citrix Xen or trust agent hosts registered in Intel® Cloud Integrity Technology.
* Appropriate asset tags and asset selections to provision to the host(s) must have been created.

**Procedure:**

1. From the Intel® CIT portal, browse to **Asset Tag Management > Certificate Management**.
2. Type the IP or hostname (as it appears in Intel® CIT), or the hardware UUID of the server to be provisioned in the **Hostname** field.
3. Using the **Tag Selection** drop-down box, choose the tag selection to be provisioned to the host, and click **Save**.
This creates a new asset certificate, and imports it into the Intel® CIT database. The certificate is matched to the appropriate host for attestation using the host's hardware UUID.
4. Under **Search Certificates**, leaving all fields blank, click **Search** (this lists all asset certificates in the database). Users should see a certificate listed with the UUID entered.
5. To the right of the certificate details, are several hyper-links. Click **Deploy**.
6. New fields appear below the certificate list. Enter the IP address or hostname of the host (along with the username and password for an account with root privileges if the host is a Citrix XenServer). Click **Provision**. The asset certificate is provisioned host's TPM.
7. Refresh the host status on the Intel® CIT server Trust Dashboard. The Asset Tag icon should turn green.

    >**Note:** For Citrix hosts, reboot to complete the provisioning process. Certificate 
              information is extended to PCR 22 after the reboot.

####4.3.8.2 Push Provisioning Method (Automated)
The push method for asset tag provisioning is initiated by the asset tag management service. The administrator creates a new asset certificate and provisions the certificate to a provisioning agent running on the asset. This section describes the steps needed to automatically generate and provision asset certificates for one or more hosts concurrently using identical tags.

>**Note:** Because the asset must have a provisioning agent running in order to write the asset certificate to the TPM, only Citrix Xen hosts with the XenServer measured boot supplemental pack installed, or open-source Xen or KVM hosts with the trust agent installed can currently be provisioned using the push method. ESXi hosts must be provisioned using the pull method.

**Prerequisites:**

* One or more Citrix Xen or trust agent hosts registered in Intel® Cloud Integrity Technology.
* Appropriate asset tags and asset selections to provision to the host(s) must have been created.

**Procedure:**

1. From the Intel® CIT portal, browse to **Asset Tag Management > Provision Tags**.
2. Select the servers to be provisioned from the **Available Servers** list by double-clicking each server to be provisioned.
3. In the **Tag Selection** box, choose either a pre-existing selection from the **Available Selections**
tab, or select **Upload XML** to use an XML file.
4. Click the **Provision** button at the bottom of the page. This automatically generates new asset certificates for each host using the specified selection of tags, and provision the asset certificates to all servers in the Servers to Provision list.
5. Refresh the trust status on the Intel® CIT server Trust Dashboard.

####4.3.8.3 Pull Provisioning Method
The pull method for asset tag provisioning is initiated from the host by the provisioning agent. The agent works in two ways: it can send the UUID of the host to receive a pre-generated valid certificate if one exists, or the agent can send an XML file to the asset tag service, which creates certificates with tag selections according to the options in XML. In either case, the SHA1 hash value of the resulting certificate is written to the host's TPM.

The asset tag provisioning agent must be run from an operating system with certain prerequisites installed, and therefore is provided on an ISO-format disk image (`assettag.iso`). This image is used with iPXE on a provisioning network to boot to the provisioning image remotely.

####4.3.8.4 PXE Image Configuration (Pull Provisioning)
**Prerequisites:**

* A working iPXE server with supporting technologies and an NFS share.
* A deployed instance of the asset tag management service.
* The asset tag provisioning image (`assettag.iso`).
* The TPM for any hosts to be provisioned using the pull method must be in the clear state with Intel® TXT activated.
 
    >**Note:** If provisioning a host running the trust agent using the pull method and the host is already registered for attestation in Intel® CIT, the TPM ownership does NOT need to be cleared. For trust agent hosts, boot to PXE, allow the  script to run, and then boot back into the normal OS.

**Procedure:**

1. Extract the contents of `assettag.iso` and copy the `casper` folder to the Network File System (NFS) share directory on the PXE server.
2. Copy the Secure Sockets Layer (SSL) certificate from your asset tag management server (located in
`/etc/intel/cloudsecurity/ssl.crt.pem`) to the PXE server and place it in the NFS share directory of the PXE server.
3. On the PXE server, edit `/tftpboot/ipxe/bootloader.cfg` and add the following arguments:

        atag_cert='http://<PXE IP Address>/<nfsshare>/ssl.crt.pem' 
        atag_username='admin' 
        atag_password='password' xml='<Path_To_XML>'
        atag_server='http://<IP Address>:<Port>/mtwilson/v2'

    >**Note:** Replace `<PXE IP Address>` with the IP address or hostname of the PXE server. Replace `<nfsshare>` with the path to the NFS share. Replace `<IP Address>` and `<Port>` with the IP address or hostname and port of the asset tag management server on the PXE network. Refer to the following sample `bootloader.cfg` file:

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
        imgargs vmlinuz root=/dev/nfs boot=casper netboot=nfs nfsroot=<PXE_server_IP>:/var/ www/ 
        nfsshare atag_username='admin' atag_password='password' atag_cert='http://
        <PXE_server_IP>/nfsshare/ ssl.crt.pem ' atag_xml='<path_to_xml>' atag_server='http://
        <Asset Tag Server IP>:<Asset Tag Server Port>/mtwilson/v2' boot

####4.3.8.5 Asset Tag Provisioning Agent Script (PXE)
**Prerequisites:**

* An iPXE server configured.
* The TPM of any ESXi hosts or trust agent hosts that are not registered in Intel® CIT must be set to the clear state and Intel® TXT/TPM must be active.

To provision a host, reboot it and use the **Boot Options** menu to boot to the provisioning PXE network during startup. The asset tag provisioning agent script automatically runs when the image loads. The script contacts the Intel® CIT server and retrieve the latest valid asset certificate for the host's hardware UUID. If no certificate exists, new certificates can be created using an XML file containing host UUIDs and the tag name/value pairs that should be assigned to them.

**Procedure:**

1. Reboot the host to be provisioned.
2. Enter the boot menu and select the network device on the PXE network. The system boots and the provisioning agent script runs.
3. If the host is running ESXi or Citrix XenServer or is not yet registered in Intel® CIT, enter the BIOS and re-enable TPM (the script automatically clears the TPM ownership).

    >**Note:**This step is not required for trust agent hosts that are registered in Intel® CIT.

4. Reboot the host to its normal operating system.

####4.3.8.6 Asset Tag Visibility and Attestation
After tag selections have been provisioned to hosts, the Intel® CIT Attestation Server can provide visibility and attestation for the asset tags. Registering a host with the Attestation Server after the host has been provisioned with asset tags enables the Attestation Server Trust Dashboard to display the tags provisioned to the host, and enables Intel® CIT to attest to the validity of the Asset Certificate.

After provisioning completes, follow the standard procedures for whitelisting and host registration. After hosts are registered, the Attestation Server Trust Dashboard page displays the new Asset Tag trust status. Hovering with the mouse over the Asset Tag trust icon displays the tags provisioned to the host.

![](https://01.org/sites/default/files/users/u29489/trust_dashboard.jpg)

The Trust Assertion now also contains the Asset Tag information, including the name/value pairs associated with the host.

![](https://01.org/sites/default/files/users/u29489/asset_tag_information.jpg)

###4.3.9 Bulk Trust Refresh
Select **Trust > Refresh All**.

The **Refresh all** icon enables the trust attestation of multiple hosts to be refreshed concurrently (as opposed to individually clicking **Refresh** for each host on the Trust Dashboard). By default, clicking the **Refresh all** icon will update the Trust Status of all registered hosts.

![](https://01.org/sites/default/files/users/u29489/refresh.png)

###4.3.10 Reports
Select **Trust > Report**.

This tool enables the retrieval of reports detailing the creation date, MLE information, trust status, and the date of the last trust status refresh. Select the hosts to be reported and then click **Get Report**.

![](https://01.org/sites/default/files/users/u29489/report.jpg)

###4.3.11 Administration

####4.3.11.1 User Account Registration
While the default user (**admin** by default, unless renamed during setup) has access to all Intel® CIT Attestation Server roles and can perform all tasks, the Attestation Server supports the ability to add new users and to limit the tasks they can perform. Intel recommends that, after the Attestation Server is deployed, one or more new user accounts are created and that access to the administrative account is restricted.

Intel® Cloud Integrity Technology 2.2 adds the ability to create new roles. Roles are defined as a collection of one or more permissions that can then collectively be applied to users for access control. While the included Attestation Server *User Interface* (UI) does not incorporate functionality for making new roles, these functions are available programmatically (refer to Javadocs for full REST API documentation).

Currently, permissions consist of a domain, an action, and a selection.

* Domains represent groups of objects. For example, hosts or MLEs would define permissions relating to host registration and MLE creation.
* Actions represent the specific permissions allowed within the domain. For instance, one permission might define access to the create action of the hosts domain, meaning this permission would enable the creation of new host objects (such as registering hosts with the Attestation Server).
* Selections represent a filter that can be used to narrow down which specific items within a domain the permission applies to. Currently, an asterisk (*) can be used to refer to “all selections”.

To maintain backwards compatibility, the roles from Intel® Cloud Integrity Technology 1.x have been re-created in the new security framework, and are included in the initial installation.
 
A description of the various roles and the procedure for creating new users follows.

####4.3.11.2 Description of Intel® Cloud Integrity Technology Roles
Following are the Intel® CIT roles:

* **Security** — Manage access to Intel® CIT APIs, approve/reject access requests, and assign roles.
* **Whitelist** — Add/edit/delete OEM, OS, MLE records and import white-list MLEs.
* **Attestation** — Add/edit/delete host records, assign MLE to a host, and get host trust status.
* **Report** — Get host trust status.
* **Audit** — Manage audit records.
* **AssetTagManagement** — Create/delete/provision Asset Tags.

####4.3.11.3 New User Creation
To create a new user:

1. Connect to the Intel® CIT web portal. 

        https://<Attestation_Server_IP_Address>:<port>/mtwilson-portal/index.html
2. Click **Register** and create a new user.
    1. Enter the username.
    2. Select a locale.
    3. Enter the password.
    4. Confirm the password.
3. Login to the Intel® CIT Attestation Server portal with admin credentials (the values of MC_FIRST_USERNAME and MC_FIRST_PASSWORD in the *mtwilson.env* file that was used for installation).
4. Select **Administration > Pending Requests** from the menu bar.
5. The portal displays a list of pending user account approvals. To approve the registered user, click
**Details**.

    ![](https://01.org/sites/default/files/users/u29489/mt_wilson.jpg)

6. Select the required roles for the new user, enter any comments, then click **Approve**.

    ![](https://01.org/sites/default/files/users/u29489/view_pending.jpg)

####4.3.11.4 View Certificates
Select **Administration > View Certificates**.

The **View Certificates** tool enables the various certificates used by the Intel® CIT Attestation Server (including the Root CA certificate, the PrivacyCA certificate, the TLS certificate, and the SAML certificate) to be downloaded.

Intel recommends backing up these certificates after installation. The default location for these certificates is the `/etc/intel/cloudsecurity` folder.

![](https://01.org/sites/default/files/users/u29489/download_certificate.jpg)

####4.3.11.5 TLS Policy Management
Select **Administration > TLS Policy Management**.

The **TLS Policy Management** page enables user to create, modify, and delete shared-scope TLS policies. A TLS policy represents an authorized TLS certificate to which the Attestation Server connects. Different TLS Policy types include raw certificate and certificate hash models, and can be applied to individual hosts or shared across many hosts. Information from the TLS certificate(s) of any host(s) to which the Attestation Server connects needs to be added using the TLS Policy Management interface. The specific TLS policy to be used for a given host connection can be selected during host registration.

A TLS policy can be created for each individual host, or, if all TLS certificates across a large number of hosts use the same root certificate authority, the root certificate can be used in the Attestation Server TLS Policy. This policy could then be used for all server connections using the same root certificate.

For ESXi hosts, the TLS certificate is managed by vCenter Server. For any given number of ESXi hosts to be registered in the Attestation Server, only the TLS certificate of the vCenter Server that manages those ESXi hosts needs to be added to an Attestation Server TLS Policy.

For legacy compatibility, the Intel® CIT 1.x TLS policies `TRUST_FIRST_CERTIFICAT`E and `INSECURE` can still be used, but are not enabled by default. To enable one or both of these TLS policies, set the `MTW_TLS_POLICY_ALLOW` variable in `mtwilson.env` prior to installation. For example:

    export MTW_TLS_POLICY_ALLOW=certificate,certificate-digest,public-key,public- keydigest,TRUST_FIRST_CERTIFICATE,INSECURE

To set the default TLS policy, use the `MTW_DEFAULT_TLS_POLICY_ID` variable. For example:

    export MTW_DEFAULT_TLS_POLICY_ID=”TRUST_FIRST_CERTIFICATE".

The TRUST_FIRST_CERTIFICATE TLS policy records the first TLS certificate used by a remote server  and accepts connections to that server using only that TLS certificate. This option requires no management by the administrator, and does not need a specific policy to be created once it is enabled.

The INSECURE TLS Policy effectively ignores TLS certificate verification.

>**Note:**  Per-host TLS policies are created at the time of whitelisting or registering individual hosts. To edit per-host TLS policies, use the **Edit Host** function for the appropriate host. Per-host TLS policies are deleted when the host they are attached to is itself deleted.

![](https://01.org/sites/default/files/users/u29489/browse_tls_policies.jpg)

1. To edit or delete an existing policy, click the name and select the appropriate choice from the pop-up menu.
2. To create a new shared TLS policy, click **Create New Policy**.

    ![](https://01.org/sites/default/files/users/u29489/create_tls_policy.jpg)

3. Enter a name for the new policy in the **Name** field.
4. Select the **Policy Type**.
    * For **Certificate policies**, the entire TLS certificate from the remote server needs to be copied (Hex or Base-64 encoded DER-format X.509 public key certificate).
    * For **Certificate Fingerprint**, copy the SHA-1, SHA-256, or SHA-384 hash of the remote server TLS certificate.
    * For **Public Key**, copy the entire Hex or Base64-encoded DER-format X.509 public key.
    * For **Public Key Fingerprint**, copy the SHA-1, SHA-256, or SHA-384 hash of the remote server public key.
5. Add a comment in the **Comment** field (optional).
6. Add the certificate, public key, or hash as appropriate for the TLS policy type.

    **Note:**	The **Add Certificate** field provides a reminder of what is required and in what format.
7. Click **Save** to save the policy. The new policy now is available for selection to assign to hosts.
 
#5.0 Configuration
##5.1 PCR Definitions

####Legacy Usage (TPM1.2)
<table>
  <tr>
    <th>PCR</th>
    <th>Measurement<br>Parameters</th>
    <th>Description</th>
    <th>Operating System</th>
  </tr>
  <tr>
    <td>PCR 0</td>
    <td>BIOS ROM and Flash Image</td>
    <td>This PCR is based solely on the BIOS version, and<br> remains identical across all hosts using the same BIOS.<br> This PCR is used as the BIOS MLE (PCRs 1-5 can also be<br> used in a BIOS MLE, but this is not recommended).</td>
    <td>• All</td>
  </tr>
  <tr>
    <td>PCR 12</td>
    <td>Data events and highly volatile events</td>
    <td>This PCR measures some of the modules which has boot<br> counters in it. It changes on every boot and resume<br> (Microsoft Windows ONLY)</td>
    <td>• Microsoft Windows Server 2012<br><br>• Microsoft Hyper-V 2012</td>
  </tr>
  <tr>
    <td>PCR 13</td>
    <td>Boot Module Details</td>
    <td>This PCR remains static except major changes such as<br> kernel module update, different device driver for<br> different OEM servers, etc. (Microsoft Windows ONLY)</td>
    <td>• Microsoft Windows Server 2012<br><br>• Microsoft Hyper-V 2012</td>
  </tr>
  <tr>
    <td>PCR 14</td>
    <td>Boot Authorities</td>
    <td>Used to record the Public keys of authorities that sign<br> OS components. Expected not to change often.<br> (Microsoft Windows ONLY)</td>
    <td>• Microsoft Windows Server 2012<br><br>• Microsoft Hyper-V 2012</td>
  </tr>
  <tr>
    <td>PCR 17</td>
    <td>ACM</td>
    <td>This PCR measures the SINIT ACM, and is platform-<br> specific. This PCR is part of the BIOS MLE. TPM1.2<br> measurements are not modular.</td>
    <td>• VMware ESXi <br><br>• Citrix Xen <br><br>• Ubuntu<br><br>• Red Hat Enterprise Linux</td>
  </tr>
  <tr>
    <td>PCR 18 </td>
    <td>MLE [Tboot +VMM]</td>
    <td>This PCR measures the tboot and hypervisor version. In<br> ESXi hosts, only the tboot version is measured.</td>
    <td>• VMware ESXi <br><br>• Citrix Xen <br><br>• Ubuntu<br><br>• Red Hat Enterprise Linux</td>
  </tr>
  <tr>
    <td>PCR 19</td>
    <td>OS Specific.<br><br>• ESXi — non Kernel modules<br><br>• Citrix Xen and TA hosts — OS + Init RD + UUID</td>
    <td>For ESXi, this PCR contains individual measurements of<br> all of the non-Kernel modules.<br>For Citrix Xen and TA hosts, this PCR is a measurement<br> of the OS, InitRD, and UUID. This changes with every<br> install due to InitRD and UUID change.</td>
    <td>• VMware ESXi <br><br>• Citrix Xen <br><br>• Ubuntu<br><br>• Red Hat Enterprise Linux</td>
  </tr>
  <tr>
    <td>PCR 20</td>
    <td>For ESXi only.<br>VM Kernel and VMK Boot</td>
    <td>This PCR is used only by ESXi hosts and is blank for all<br> other host types.</td>
    <td>• VMware ESXi</td>
  </tr>
  <tr>
    <td>PCR 22</td>
    <td>Asset Tag</td>
    <td>This PCR contains the measurement of the SHA1 of the<br> Asset Tag Certificate provisioned to the TPM, if any.</td>
    <td>• VMware ESXi<br><br>• Citrix Xen</td>
  </tr>
</table>

####Details and Authorities Usage (TPM2.0)

<table>
  <tr>
    <th>PCR</th>
    <th>Measurement<br>Parameters</th>
    <th>Description</th>
    <th>Operating System</th>
  </tr>
  <tr>
    <td>PCR 0 </td>
    <td>BIOS ROM and Flash Image</td>
    <td>This PCR is based solely on the BIOS version, and<br> remains identical across all hosts using the same BIOS.<br> This PCR is used as the BIOS MLE (PCRs 1-5 can also be<br> used in a BIOS MLE, but this is not recommended).</td>
    <td>• All</td>
  </tr>
  <tr>
    <td>PCR 12</td>
    <td>Data events and highly volatile events</td>
    <td>This PCR measures some of the modules which has boot<br> counters in it. It changes on every boot and resume<br> (Microsoft Windows ONLY)</td>
    <td>• Microsoft Windows Server 2012 <br><br>• Microsoft Hyper-V 2012</td>
  </tr>
  <tr>
    <td>PCR 13</td>
    <td>Boot Module Details</td>
    <td>This PCR remains static except major changes such as<br> kernel module update, different device driver for<br> different OEM servers, etc. (Microsoft Windows ONLY)</td>
    <td>• Microsoft Windows Server 2012<br><br>• Microsoft Hyper-V 2012</td>
  </tr>
  <tr>
    <td>PCR 14</td>
    <td>Boot Authorities</td>
    <td>Used to record the Public keys of authorities that sign<br> OS components. Expected not to change often.<br> (Microsoft Windows ONLY)</td>
    <td>• Microsoft Windows Server 2012<br><br>• Microsoft Hyper-V 2012</td>
  </tr>
  <tr>
    <td>PCR 17</td>
    <td>Details</td>
    <td>BIOS AC registration info<br>Digest of Processor S-CRTM<br>Digest of Policycontrol<br>Digest of all matching elements used by the policy<br>Digest of STM<br>Digest of Capability field of OsSinitData<br>Digest of MLE<br>For TA hosts, this PCR includes measurements of the OS, InitRD, and UUID. This changes with every install due to InitRD and UUID change.</td>
    <td>• VMware ESXi<br><br>• Citrix Xen<br><br>• Ubuntu<br><br>•Red Hat Enterprise Linux</td>
  </tr>
  <tr>
    <td>PCR 18</td>
    <td>Authorities</td>
    <td>Digest of public key modulus used to verify SINIT signature<br>Digest of Processor S-CRTM<br>Digest of Capability field of OSSinitData table<br>Digest of PolicyControl field of used policy<br>Digest of LCP</td>
    <td>• VMware ESXi<br><br>• Citrix Xen<br><br>• Ubuntu<br><br>•Red Hat Enterprise Linux</td>
  </tr>
  <tr>
    <td>PCR 19 </td>
    <td>OS<br>Specific.<br><br>• ESXi — non Kernel modules<br><br>• Citrix Xen — OS + Init RD + UUID</td>
    <td>For ESXi, this PCR contains individual measurements of all of<br> the non-Kernel modules.<br>For Citrix Xen, this PCR is a measurement<br> of the OS, InitRD, and UUID. This changes with every<br> install due to InitRD and UUID change.</td>
    <td>• VMware ESXi<br><br>• Citrix Xen<br></td>
  </tr>
  <tr>
    <td>PCR 20</td>
    <td>For ESXi only.<br>VM Kernel and VMK Boot</td>
    <td>This PCR is used only by ESXi hosts and is blank for all<br> other host types.</td>
    <td>• VMware ESXi</td>
  </tr>
  <tr>
    <td>PCR 22</td>
    <td>Asset Tag</td>
    <td>This PCR contains the measurement of the SHA1 of the<br> Asset Tag Certificate provisioned to the TPM, if any.</td>
    <td>• VMware ESXi<br><br>• Citrix Xen</td>
  </tr>
</table>

##5.2 Tested Platforms

<table>
  <tr>
    <th>OEM</th>
    <th>Model</th>
  </tr>
  <tr>
    <td rowspan="2">DELL*</td>
    <td>R720</td>
  </tr>
  <tr>
    <td>R710</td>
  </tr>
  <tr>
    <td rowspan="4">CISCO* UCS</td>
    <td>B200M3</td>
  </tr>
  <tr>
    <td>C220M3</td>
  </tr>
  <tr>
    <td>C240M3</td>
  </tr>
  <tr>
    <td>5108</td>
  </tr>
  <tr>
    <td rowspan="2">HP*</td>
    <td>BL460C G8</td>
  </tr>
  <tr>
    <td>DL380 G7</td>
  </tr>
  <tr>
    <td rowspan="4">Intel® EPSD</td>
    <td>S2600GZ</td>
  </tr>
  <tr>
    <td>S5520UR</td>
  </tr>
  <tr>
    <td>S2600WT2</td>
  </tr>
  <tr>
    <td>S2600WT2R</td>
  </tr>
  <tr>
    <td>IBM*</td>
    <td>X3650M4</td>
  </tr>
  <tr>
    <td rowspan="2">Super Micro*</td>
    <td>X9DRD-iF</td>
  </tr>
  <tr>
    <td>X10SLH-F/X10SLM+-F</td>
  </tr>
  <tr>
    <td>Quanta</td>
    <td>D51B-1U</td>
  </tr>
</table>

##5.3 Whitelisting Guidelines

Whitelisting consists of extracting known-good MLE values to use for later attestation. While a known-good host is used to provide these values, the MLEs are stored in the Attestation Service database and are only changed when deleted or overwritten by user action. If the known-good host changes for any reason, the MLEs already captured are not updated unless a user with the appropriate roles repeats the white-listing procedure and overwrites the MLEs with new, updated values.

Registration of the known-good host for attestation is optional.
MLEs are divided into two types: BIOS and VMM. To register a given host, MLEs appropriate for that host's BIOS and OS/hypervisor configuration must already exist in the Intel® CIT database.

**For BIOS MLEs:**

* Select the **OEM** option to provide whitelist for each OEM type and BIOS version. All the hosts of a given OEM type & BIOS version are verified with this whitelist.
* Select the **HOST** option to provide whitelist by specific host and BIOS version.

**For VMM/OS MLEs:**

* Select the **OEM** option to provide whitelist for each OEM type and VMM/OS version. All the hosts of a given OEM type platform, & VMM/OS version are verified with this whitelist.
* Select the **HOST** option to provide whitelist by host and VMM/OS version. This whitelist is used to verify ONLY the specified host.
* Select the **GLOBAL** option to provide the whitelist for each VMM/OS version and build number. 
* All servers/hosts across all OEM types using the same platform run this specified VMM/OS version and build are verified with this whitelist.

    **Note:** OEM and global VMM MLEs are specific to server platforms. If your data center consists of a single OS/hypervisor version but has dual-platform based servers, a separate VMM MLE is required for each of the two platforms even though the OS/hypervisor configuration is otherwise uniform.
 
##5.4 MLE Administration
Intel® CIT automatically generates MLE names based on their classification as VMM or BIOLS MLEs, the specific type of MLE (Global, OEM, or Host), and details captured from the host during the import. These values include the server platform (Romley, Thurley, etc), the name and version numbers of the OEM, OS, BIOS, and hypervisor as appropriate. For example,

    IBM_Thurley_VMware_ESXi_5.1.0-799733

is an OEM-level VMM MLE imported from an IBM Thurley server running ESXi version 5.1.0 build 799733. This VMM MLE can be used to attest the OS/hypervisor component of any IBM Thurley-based server running ESXi 5.1.0 build 799733, but cannot be used to attest an HP or Dell host, or any host running a different version of ESXi or a different hypervisor.

Typically, only a single MLE is needed for a given platform and hypervisor or BIOS version. However, there are some use cases where different modules are present in a VMM MLE even though the version remains the same. For example, using the Cisco Nexus 1000 virtual switch adds several module entries for a VMware ESXi host, and yet the version and build number for ESXi does not change. If only some hosts in your data center are using the Cisco Nexus 1000, you would need two separate VMM MLEs to attest those hosts with and without the additional modules. Otherwise, one set of hosts attest as untrusted depending on whether the host used to import the MLE was configured to use the virtual switch. Hosts attest as untrusted if:

* They contain one or more modules that do not exist in the whitelist MLE.
* They do not contain one or more modules that do exist in the whitelist MLE.
* Any hash values for PCRs or modules for the host do not match those values in the MLE.

**Important note for ESXi hosts and VMware High Availability:**

When High Availability is enabled for a cluster of ESXi hosts, vCenter pushes an agent to each host in the cluster. This agent is included in the modules attested by the Attestation Server, but is not measured until the next reboot of each affected host. Intel recommends rebooting each host in such a cluster after High Availability is enabled so that the VMM measurements are uniform.

**Important Note for Microsoft Windows Server 2012:**

Modifying the installed features (Active Directory service, DNS, Hyper-V, and so on) on a Microsoft Windows Server system causes the extended measurement of PCR 13 and/or PCR 14 to change. Intel recommends rebooting hosts after enabling/disabling/upgrading features to ensure that the current measurements in the TPM correspond to the actual system configuration, so that the VMM measurements are uniform.

When importing a new MLE when an existing MLE of the same version information already exists in the database, Intel® CIT automatically checks to see whether any PCRs or modules have changed. If they have, the default behavior is to add a new MLE without overwriting the original, with a numerical tag at the end of the name (001, 002, and so on). This can be overridden in the UI by selecting the **Overwrite** option on the **Import Whitelist MLE** page. This causes the Intel® CIT to overwrite the existing MLE regardless of whether any PCRs or modules have changed. Only the MLE of the selected type (VMM or BIOS, global, OEM, or host) and identical versions are overwritten.

In the case of an environment upgrade (like upgrading from one ESXi version to another), it is important to import the new whitelist MLE value first, before upgrading the remainder of the environment. After importing the new, updated MLEs, perform the production upgrade and then re-register the hosts. By re-registering the hosts, they are automatically assigned to the correct, updated MLEs.


##5.5 TLS Policy Overview
Intel® CIT validates the authenticity of connections through the use of various TLS verification policies.

###5.5.1 TLS Policy Types
The Intel® CIT Attestation Service uses six types of TLS policies:

<table>
  <tr>
    <th>Policy Type</th>
    <th>Behavior</th>
    <th>Shared</th>
    <th>Per-Host</th>
  </tr>
  <tr>
    <td>Certificate</td>
    <td>The certificate policy requires one or more trusted certificates or CA certificates and only connects to a peer whose certificate either is a trusted certificate or is signed by a CA that is trusted. This policy type also performs hostname verification. <br><b>Note:</b> The remote server's hostname must be resolvable from the Intel® CIT server.</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Certificate Fingerprint</td>
    <td>This policy stores the SHA1 hash of the certificate for validation rather than the entire certificate itself.</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Public Key</td>
    <td>The public key policy requires one public key parameter and only connects to a peer using that key. This is similar to SSH public key authentication of clients and hosts. Hostname verification is NOT performed when using public key TLS policies.</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Public Key Fingerprint</td>
    <td>This policy stores the SHA1 hash of the public key for validation rather than the public key itself.</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>TRUST_FIRST_CERTIFICATE</td>
    <td>This policy stores the first certificate encountered when connecting to a host, and uses that certificate for all future TLS validation with that host. This was the default TLS policy used in Intel® Cloud Integrity,Technology 1.x, and is disabled by default.</td>
    <td>Yes</td>
    <td>No</td>
  </tr>
  <tr>
    <td>INSECURE</td>
    <td>This policy disables all TLS validation. All connections are accepted regardless of TLS certificates. This is disabled by default.</td>
    <td>Yes</td>
    <td>No</td>
  </tr>
</table>

###5.5.2 Policy Scope
TLS policies can be per-host or shared across multiple hosts.

* **Per-Host** — A per-host TLS policy is an individual, per-host TLS policy. When the host is deleted, its per-host TLS policy is automatically deleted as well. Policies using the per-host scope can be created on the individual host registration and whitelisting UI pages, and edited on the **Edit Host** page for the appropriate host.
* **Shared** — A shared TLS policy might be referenced by multiple host records. When a host is deleted that referenced a shared TLS policy, the shared policy continues to exist regardless if there are any remaining hosts that are referencing it. Shared policies must be explicitly deleted by the user. Shared policies of all types can be created and edited under the **Administration** tab.
 
Intel® CIT requires a TLS policy to be defined for any remote host to which it connects. If no TLS policy is defined, or if the TLS information does not match the TLS policy, the connection fails.

###5.5.3 Default Policy Selection.
Any shared-scope policy can be defined as the “default” TLS policy for a given Intel® CIT environment. For example, if all TLS certificates for all hosts in the attestation environment have been signed by the same CA certificate, that CA certificate can be used to create a shared-scope certificate policy, and this same policy could be used to validate all TLS connections with all attested hosts. By configuring this
policy as the default TLS policy, Intel® CIT uses this specific policy for all hosts unless another policy is specified.

In the Intel® CIT UI, this mostly means that the default policy is automatically selected from the drop- down list when registering hosts. From an API perspective, it means that, when calling a registration API, if no TLS policy is specifically defined in the call, the default TLS policy is used. Using a shared default policy that is valid across all hosts in the attestation environment can greatly simplify TLS policy and host management.

**Note:** During installation, the only two shared-scope policies that might be available are `TRUST_FIRST_CERTIFICATE` and `INSECURE`, and these only if they have actually been enabled. All other policies must be user-created after installation.

To define a default TLS policy, edit the `mtwilson.properties` file and set the value of `mtwilson.default.tls.policy.id` to either the UUID or the name of the shared-scope TLS policy to be set as the default. Restart Intel® CIT to affect the change.

###5.5.4 Intel® Cloud Integrity Technology 1.x Behavior
In Intel® Cloud Integrity Technology 1.x, only two policies were available to validate the TLS certificates of remote hosts: `TRUST_FIRST_CERTIFICATE` (default) and `INSECURE`.

* **TRUST_FIRST_CERTIFICATE** recorded the first TLS certificate encountered when connecting to a host, and used that certificate to validate future connections.
* **INSECURE** turned off all TLS certificate validation entirely (all connections were trusted regardless of TLS certificates).

To configure Intel® Cloud Integrity Technology 2.2 to use the same TLS policy behavior as was used in Intel® Cloud Integrity Technology 1.x, configure the `mtwilson.properties` file with the following settings:

    mtwilson.tls.policy.allow=TRUST_FIRST_CERTIFICATE 
    mtwilson.default.tls.policy.id=TRUST_FIRST_CERTIFICATE

This can be done automatically during installation by setting the following variables in `mtwilson.env`:

    export MTW_TLS_POLICY_ALLOW= TRUST_FIRST_CERTIFICATE 
    export MTW_DEFAULT_TLS_POLICY_ID=TRUST_FIRST_CERTIFICATE

##5.6 Database Configuration for Remote Database Servers
By default, Intel® Cloud Integrity Technology deploys its own database on a local machine, it is also possible to use a remote database server. If using an external server is required, the remote database must be configured to accept remote connections.

For Postgres, edit the `/etc/postgresql/9.3/main/pg_hba.conf` file and add the following line:

    host    all     all    <IP RANGE>/<SUBNET>    password

Using a remote Postgres database also requires modifying the `postgresql.conf` file (in the same folder as `pg_hba.conf`) to include the Intel® CIT server in the `listen_addresses` setting, which is commented out by default.
 
    # - Connection Strings -
    listen_addresses = '*'

Setting this value to “'*'” enables connections from all addresses. This can be restricted to only the Intel® CIT server(s), or to a specific IP range that includes the Intel® CIT server(s).

Prior to running the Intel® CIT installation, the Intel® CIT user (`root` by default) and the database schema (`mw_as` by default) must be created on the remote database server, and full rights over the database must be given to the user. These steps are not required if the database resides on the same machine as the Intel® CIT services.

##5.7 SSL Changes from Intel® CIT 1.x to Intel® CIT 2.x
Intel® Cloud Integrity Technology 1.x releases use a default policy of `TRUST_FIRST_CERTIFICATE` that assumes that hosts are in a secure network when being registered with Intel® CIT. If there is an attacker on the network during registration, it is possible to mount a man-in-the-middle attack by exploiting this policy. It is possible to change the default policy, but other policies have limited support in Intel® CIT 1.x.

Intel® Cloud Integrity Technology 2.2 releases improve on this by enabling the client to specify the TLS policy for each host registration as either insecure, a known public key, or a trusted certificate with hostname verification (with public key or certificates provided during registration). However, this change is only available in the v2 APIs because it would break compatibility with 1.x clients if it were made available in the v1 APIs.

Therefore, it is important to note that hosts registered using the v1 APIs of Intel® Cloud Integrity Technology 2.2 releases continue to use the server-configured default policy. When additional security is required, hosts should be registered using the v2 APIs that enable the TLS policy to be specified by the client.
For additional details, refer to [Section 4.3.11.5](#43115-tls-policy-management), **“TLS Policy Management”**.

##5.8 Command-Line Interface

###5.8.1 Attestation Service
This section describes commands that can be run from the command line on the Attestation Service server.


####5.8.1.1 Check Server Version
The following command displays the server version:

    mtwilson version
    MtWilson Linux Utility 
    Version 3.0-SNAPSHOT
    Build <date> (<source branch>)

####5.8.1.2 Check Server Status
To check the server status:

    mtwilson status
    Checking Tomcat process... Running (pid <pid>)
    Checking if mtwilson is deployed on webserver...Deployed 
    Checking if mtwilson-portal is deployed on webserver... Deployed

####5.8.1.3 Start and Stop the Server
To start the Attestation Server:

    mtwilson start

To stop the Attestation Server:

    mtwilson stop

To restart the Attestation Server:

    mtwilson restart

####5.8.1.4 Change the Database Password and Update Configuration Files
This change the current database password and updates the relevant Attestation Service configuration files with the new password.

    mtwilson change-db-pass

####5.8.1.5 Output Attestation Service SSH Key and SAML Certificate Fingerprints

        mtwilson fingerprint

    == SSH HOST KEYS == 
    98:07:72:61:42:54:86:96:11:c0:07:9b:ac:8d:c8:67 (ECDSA-256)
    98:de:31:42:80:e0:61:ae:db:ab:9d:df:09:e3:45:f8 (DSA-1024)
    22:95:2a:72:e2:41:94:f2:08:20:0e:76:fd:39:00:da (RSA-2048)
    88:bf:60:02:05:d5:26:62:03:79:09:e7:96:26:b5:83 (ED25519-256)
    == MT WILSON SAML CERTIFICATE ==
    Owner: CN=mtwilson, OU=Mt Wilson, O=Intel, L=Folsom, ST=CA, C=US
    Valid from: Fri Aug 21 13:01:28 PDT 2015 until: Mon Aug 18 13:01:28 PDT 2025 
        MD5: 36:9D:B2:D2:12:6B:12:4C:9D:51:C5:00:38:0D:31:F4
        SHA1: 07:88:E6:41:32:CE:D9:6E:A0:94:0E:17:D2:2F:4E:89:1C:32:51:98


####5.8.1.6 Detect and Output Currently-Installed Version of and Installation Location Java
This command is used for troubleshooting. If the Attestation Service cannot detect a valid version of Java, installation and functionality fail. The Java version must be equal or greater than the specified minimum Java version in the installation answer file.

    mtwilson java-detect

    JAVA_HOME=/usr/share/jdk1.7.0_51 
    java_bindir= 
    java=/usr/share/jdk1.7.0_51/bin/java

####5.8.1.7 Detect and Output Currently Installed Version and installation location of Tomcat
    mtwilson tomcat-detect

    TOMCAT_HOME=/opt/mtwilson/share/apache-tomcat-7.0.34 
    tomcat_bin=/opt/mtwilson/share/apache-tomcat-7.0.34/bin/catalina.sh 
    tomcat="env
    PATH=/opt/mtwilson/share/jdk1.7.0_51/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/ usr/bin:/sbin:/bin:
    JAVA_HOME=/opt/mtwilson/share/jdk1.7.0_51 
    CATALINA_HOME=/opt/mtwilson/share/apache-tomcat-7.0.34 
    CATALINA_BASE=/opt/mtwilson/share/apache-tomcat 7.0.34 
    CATALINA_CONF=/opt/mtwilson/share/apache-tomcat-7.0.34/conf/opt/mtwilson/share/ apache-tomcat-7.0.34/bin/catalina.sh"

####5.8.1.8 Generate a New Tomcat SSL Certificate
    mtwilson tomcat-sslcert

####5.8.1.9 Check the Status of the Tomcat Web Server
This command also outputs the Tomcat TLS certificate fingerprint information.

    mtwilson tomcat-status

    Checking Tomcat process... Running (pid 31418)
    Owner: CN=10.1.71.130, CN=127.0.0.1, OU=Mt Wilson, O=Trusted Data Center, C=US 
    Valid from: Fri Aug 21 13:01:18 PDT 2015 until: Mon Aug 18 13:01:18 PDT 2025
        MD5:  DF:AE:44:60:12:10:5D:2B:04:CE:BE:0A:AE:D6:45:39
        SHA1: C5:B8:5D:90:E1:3D:42:58:F0:13:02:38:54:C9:66:4C:0D:C3:27:AF

####5.8.1.10 Backup and Restore All Keys, Certificates, and Secrets Used by the Attestation Service
These commands backup and restore all Attestation Service keys, certificates, and secrets to/from an encrypted blob file. These can be used to back up and restore keys when performing Attestation Service re-installations, and to restore functionality and access to data in the event of an accidental deletion.

An encryption password must be set before running these commands. This password is used to encrypt or decrypt the secrets to/from the encrypted blob file. To set the encryption password, export the `MTWILSON_PASSWORD` variable with a password value.

    export MTWILSON_PASSWORD=<password>

    mtwilson key-backup
    Keys backed up to: /var/mtwilson/key-backup/mtwilson-keys_2015-09-03.135329.enc

    mtwilson key-restore <path_to_file>
    mtwilson key-restore /var/mtwilson/key-backup/mtwilson-keys_2015-09-03.135329.enc 
    Keys restored from: /var/mtwilson/key-backup/mtwilson-keys_2015-09-03.135329.enc
 
####5.8.1.11 Execute All Setup Tasks
The setup tasks are documented in the next section. The following command executes all setup tasks, in order:

    mtwilson setup

Any environment variables needed by the setup tasks should be set before running the command. When all the setup tasks complete successfully, there is no output on the screen. Errors and warnings are shown on the screen.

####5.8.1.12 Execute Specific Setup Tasks
If you need to execute a specific setup task, you can name one or more tasks to execute in order on the command line. The following example executes two tasks:

    mtwilson setup task1 task2

####5.8.1.13 Validate a Setup Task Without Executing It
If you need to check that a setup task has completed successfully, but do not want to execute it (validation or dry run), you can use the **--noexec** option.

    mtwilson setup <tasks...> --no-exec

####5.8.1.14 Force Execution of a Setup Task Even if It is Already Validated
Normally, if a setup task has already been successfully completed, its execution is skipped. If you want to force that task to run again, you can use the **--force** option.

    mtwilson setup <tasks...> --force

####5.8.1.15 Continue Executing Subsequent Setup Tasks Even if One Fails
Normally, if a setup task fails to complete, subsequent tasks are skipped. If you want to try running subsequent tasks anyway, you can use the **--continue** option.

    mtwilson setup <tasks...> --continue

####5.8.1.16 Uninstall
The uninstall command removes the Attestation Server files but keeps the configuration, keys, and any credentials for remote services. To completely remove the Attestation Service and its data, use the **zeroize**, **erase-data**, and **erase-users -all** commands first, because as they are not available after uninstall.

    mtwilson uninstall

To erase all data (excluding user information) from the Attestation Service database:

    mtwilson erase-data

To erase user data from the Attestation Service database:

    mtwilson erase-users < --all >

By default, **erase-users** deletes all users except those with the word “admin” in their names. To delete all users including administrative users, use the **-all** switch. Note that this terminates all access to the Attestation Service, but the data remains in the database.

To immediately delete all certificates and cryptographic keys from the Attestation Service and the database:

    mtwilson zeroize

####5.8.1.17 Help
Displays basic command options.

    mtwilson help

    Usage: mtwilson {
                     change-db-pass|erase-data|erase-users|fingerprint|help|
                     glassfish-detect|glassfish-enable-logging|glassfish-sslcert| 
                     glassfish-status|java-detect|mysql-detect|mysql-sslcert| 
                     tomcat-detect|tomcat-sslcert|tomcat-status|key-backup|
                     key-restore|restart|setup|start|status|stop|uninstall|version| zeroize}

###5.8.2 Trust Agent
The following commands can be run from the command line for both Linux and Microsoft Windows hosts.

####5.8.2.1 Start
    tagent start

    Started trust agent

####5.8.2.2 Stop
    tagent stop

    Stopped trust agent

####5.8.2.3 Restart

    tagent restart

    Stopped trust agent
 
    Started trust agent

####5.8.2.4 Status

    tagent status

    Trust agent is running

Or, if the service is not running, this displays instead:

    Trust agent is not running	

####5.8.2.5 Version
    tagent version	

    trustagent Version 2.0-SNAPSHOT

    Build release-2.0 at 2014-07-16T15:37:28.702-0700
 

####5.8.2.6 Authorize
This command forces the Trust Agent to re-establish all certificates and authentication with the Attestation Server. This can be used if, for example, the Attestation Server has been re-installed and now uses new certificates.

    tagent authorize

    Stopped trust agent 

    Started trust agent

####5.8.2.7 Setup
This command is fully described in the Trust Agent subsection of the Installation and Configuration Options section of this guide.

    tagent setup --stdout

####5.8.2.8 Uninstall
This command uninstalls the Trust Agent, but does not remove any other component. If the Trust Agent is uninstalled and then re-installed, the host record in the Attestation Service is not automatically removed. After re-installing the Trust Agent, the host should be re-registered in the Attestation Server.

    tagent uninstall --purge 
    Stopped trust agent
    Stopping Monit service...

####5.8.2.9 Help
    tagent help

    Usage: /usr/local/bin/tagent start|stop|authorize|start-http-server|version 
    Usage: /usr/local/bin/tagent setup [--force|--noexec] [task1 task2 ...] 
    Available setup tasks:
    configure-from-environment 
    create-keystore-password 
    create-tls-keypair
    create-admin-user 
    create-tpm-owner-secret 
    create-tpm-srk-secret         
    create-aik-secret
    take-ownership
    download-mtwilson-tls-certificate download-mtwilson-privacy-ca-certificate 
    request-endorsement-certificate
    request-aik-certificate register-tpm-password

##5.9 Installation and Configuration Options

###5.9.1 Attestation Service
The Attestation Service can be configured during installation using an answer file. If an answer file is not provided or a required option is missing, the installer prompts the user for the required information. The answer file must be named `mtwilson.env` and should be placed in the same directory as the installer, or in the `/root/` directory.

After installation, configuration is managed by several `.properties` files located in the
`/etc/intel/cloudsecurity/` directory. These files are encrypted by default. Use caution when modifying these files, as incorrect configuration can cause the Attestation Service to stop functioning.

####5.9.1.1 Installation Options

####Table 1. Installation Options (set in *mtwilson.env*)
<table>
  <tr>
    <th>Environment Variable</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>ADD_POSTGRESQL_REPO</i></td>
    <td>yes</td>
    <td>Required to download and install <br>PostgreSQL 9.3 if installing on Ubuntu <br> 12.04. Unnecessary if PostgreSQL 9.3 <br>has already been downloaded. </td>
  </tr>
  <tr>
    <td><i>DATABASE_HOSTNAME</i></td>
    <td>127.0.0.1</td>
    <td>The IP Address or hostname of the<br>database server. This can be the local<br> machine (default) if the database<br> resides on the Attestation Service VM,<br> or can be set to a remote server's IP<br> Address or hostname if the database<br> is set up elsewhere. See the <br>configuration instructions for remote<br> databases in Section 5.6.</td>
  </tr>
  <tr>
    <td><i>DATABASE_PASSWORD</i></td>
    <td rowspan="2">password</td>
    <td rowspan="2">The password for the Attestation <br>Service database.</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.password</i></td>
  </tr>
  <tr>
    <td><i>DATABASE_PORTNUM</i></td>
    <td>5432</td>
    <td>The port number of the database<br> server. By default, use 5432 for<br> PostgreSQL.</td>
  </tr>
  <tr>
    <td><i>DATABASE_SCHEMA</i></td>
    <td>mw_as</td>
    <td>The schema name for the Attestation<br> Service database. The default is<br> “mw_as”. <br>If a schema name other than the<br> default is desired, it must be manually<br> created on the database server, along<br> with a user with full privileges over<br> the schema, before the Attestation<br> Service installation is performed.<br>The installer only creates a database<br> schema named “mw_as”, but can use<br> a pre-existing schema of any name
</td>
  </tr>
  <tr>
    <td><i>DATABASE_USERNAME</i></td>
    <td rowspan="2">root</td>
    <td rowspan="2">The user name for the Attestation<br> Service database</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.user</i></td>
  </tr>
  <tr>
    <td><i>DATABASE_VENDOR</i></td>
    <td>postgres</td>
    <td>The database vendor. Currently the<br> only accepted value is <b>postgres</b>.</td>
  </tr>
  <tr>
    <td><i>INSTALL_LOG_FILE</i></td>
    <td><i>/tmp/mtwilson-install.log</i></td>
    <td>Sets the path for the installation log.</td>
  </tr>
  <tr>
    <td><i>INSTALL_PKGS</i></td>
    <td>"postgres java tomcat logrotate privacyca<br> SERVICES PORTALS"</td>
      <td>Tells the installer which packages to<br> be installed as a space-separated list.<br> It takes the following possible<br> options: <br>• <b>postgres</b> (Installs the postgresql<br> database server)<br>• <b>java</b> (Installs Java 7u51 SDK)<br>• <b>tomcat</b> (Installs the tomcat web<br> server)<br>• <b>privacyca </b>(Installs the<br> Attestation Service certificate<br> authority)<br>• <b>SERVICES</b> (Installs the non-<br> portal Attestation Service<br> services)<br>• <b>PORTALS</b> (Installs the<br> Attestation Service UI portal)<br>• <b>monit</b> (Installs the monit process<br> monitor for process availability)<br>• <b>logrotate</b> (installs the logrotate<br> log management service)</td>
  </tr>
  <tr>
    <td><i>INSTALLED_MARKER_FILE</i></td>
    <td><i>/var/opt/intel/.mtwilsonInstalled</i></td>
    <td>Creates an installation flag in the<br> designated location that can be used<br> by ISVs to confirm whether the<br> Attestation Service installation has<br> been completed.</td>
  </tr>
  <tr>
    <td><i>JAVA_REQUIRED_VERSION</i></td>
    <td>1.7.0_51</td>
    <td>The minimum required Java version.<br> The value shown is the default.</td>
  </tr>
  <tr>
    <td><i>LOG_COMPRESS</i></td>
    <td>compress</td>
    <td>Compresses old rotated logs in <i>.zip<br> format</i>.This setting used is only if <b>Logrotate</b><br> is installed.</td>
  </tr>
  <tr>
    <td><i>LOG_COPYTRUNCATE</i></td>
    <td>copytruncate</td>
    <td>Truncate the original log file in place<br> after creating a copy, instead of <br>moving the old log file and optionally<br> creating a new one. <br>This setting used is only if <b>Logrotate</b><br> is installed.</td>
  </tr>
  <tr>
    <td><i>LOG_DELAYCOMPRESS</i></td>
    <td>delaycompress</td>
    <td>Postpones compression of older<br> rotated log files until the next log<br> rotation.<br>This setting used is only if <b>Logrotate</b><br> is installed.</td>
  </tr>
  <tr>
    <td><i>LOG_OLD</i></td>
    <td>2</td>
    <td>Sets the number of log rotations to<br> retain.<br>This setting used is only if <b>Logrotate</b><br> is installed.</td>
  </tr>
  <tr>
    <td><i>LOG_ROTATION_PERIOD</i></td>
    <td>daily</td>
    <td>Sets the time period used for log<br> rotation. Acceptable values can include daily, hourly, weekly, monthly,<br> and yearly.<br>This setting used is only if <b>Logrotate</b><br> is installed.</td>
  </tr>
  <tr>
    <td><i>LOG_SIZE</i></td>
    <td>100M</td>
    <td>Creates a new log file and rotates at<br> this size threshold. <br>This setting used is only if <b>Logrotate</b><br> is installed.</td>
  </tr>
  <tr>
    <td><i>MC_FIRST_PASSWORD</i></td>
    <td>mypassword</td>
    <td>The password for the administrative<br> user defined in <br><i>MC_FIRST_USERNAME</i>.</td>
  </tr>
  <tr>
    <td><i>MC_FIRST_USERNAME</i></td>
    <td>admin</td>
    <td>The username that is used for the<br> initial default administrative user. This<br> user account is used to approve any<br> additional users created through the<br> <b>Registration</b> link on the logon page<br> of the portal.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_API_BASEURL</i></td>
    <td>https://${MTWILSON_SERVER}:<br>8443/<br>mtwilson/v1</td>
    <td>The Base URL for Intel® CIT v1 APIs.<br> This value should be set to:<br><i>"https://${MTWILSON_SERVER}:{PORT}/mtwilson/v1"</i><br>Replace <i>{PORT}</i> with the port for the<br> web server that is used (8443 for<br> Tomcat by default).</td>
  </tr>
  <tr>
    <td><i>MTWILSON_OWNER</i></td>
    <td>root</td>
    <td>Sets the user that owns the<br> Intel® CIT installation (root by<br>default).This user is created if it does<br> not already exist.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_OWNER_PASSWORD</i></td>
    <td>mypassword</td>
    <td>Sets the password for the Intel® CIT<br> owner user specified above if it does<br> not already exist. Not used if the user<br> already exists (does not change<br> existing passwords).</td>
  </tr>
  <tr>
    <td><i>MTWILSON_SERVER</i></td>
    <td><i>Myserver.mydomain.com</i></td>
    <td>The IP Address or hostname of the<br> Attestation Service server.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_ADMIN_PASSWORD</i></td>
    <td>mypassword</td>
    <td>Password for the account that is used<br> for pull tag provisioning.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_ADMIN_USERNAME</i></td>
    <td>tagadmin</td>
    <td>Username for the account that is used<br> for pull tag provisioning.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_CERT_IMPORT_AUTO</i></td>
    <td>TRUE</td>
    <td>If set to <b>TRUE</b>(default), all asset tag<br> certificates are automatically imported<br> to be matched to an appropriate host<br> for tag attestation.<br>If set to <b>FALSE</b>, the certificates are<br> not imported automatically. <br>Attestation of asset tag information<br> depends on the certificate being<br> imported, so it is recommended that<br> this be set to <b>TRUE</b> for most<br> deployments.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_HTML5_DIR</i></td>
    <td><i>/usr/share/apache-tomcat-7.0.34/<br>webapps/mtwilson-portal/tag</i></td>
    <td>The path to the asset tag HTML5<br> information. This path can change if<br> the web service has been installed in a<br> directory other than the path used by<br> default.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_KEY_PASS</i></td>
    <td>mypassword</td>
    <td>Intel® CIT tag key password.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_KEYSTORE</i></td>
    <td>/opt/mtwilson/configuration/ serverAtag.jks</td>
    <td>Intel® CIT tag keystore<br>path.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_KEYSTORE_PASS</i></td>
    <td>mypassword</td>
    <td>Intel® CIT tag keystore<br>password.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TAG_SERVER_PRIVATE</i></td>
    <td>192.168.1.1</td>
    <td>The IP Address for the adapter on the<br> private PXE network used for pull<br> provisioning. Not required if pull<br> provisioning is not used.</td>
  </tr>
  <tr>
    <td><i>NO_POSTGRES_MONIT</i></td>
    <td>FALSE</td>
    <td>Do not install PostgreSQL<br> configuration for <b>monit</b>.</td>
  </tr>
  <tr>
    <td><i>NO_TOMCAT_MONIT</i></td>
    <td>FALSE</td>
    <td>Do not install Tomcat configuration for<br> <b>monit</b>.</td>
  </tr>
  <tr>
    <td><i>POSTGRES_DATABASE</i></td>
    <td>${DATABASE_SCHEMA}</td>
    <td>The schema name for the Attestation<br> Service database. This should not be<br> changed, as it is set by the <br><i>DATABASE_SCHEMA</i> variable.</td>
  </tr>
  <tr>
    <td><i>POSTGRES_HOSTNAME</i></td>
    <td>${DATABASE_HOSTNAME}</td>
    <td>The IP Address or hostname of the<br> database server. This should not be<br> changed, as it is set by the<br> <i>DATABASE_HOSTNAME</i> variable.</td>
  </tr>
  <tr>
    <td><i>POSTGRES_PASSWORD</i></td>
    <td>${DATABASE_PASSWORD}</td>
    <td>The password for the Intel® CIT<br> database. This should not be changed,<br> as it is set by the<br> <i>DATABASE_PASSWORD</i> variable.</td>
  </tr>
  <tr>
    <td><i>POSTGRES_PORTNUM</i></td>
    <td>${DATABASE_PORTNUM}</td>
    <td>The port number for the Postgres<br> server.</td>
  </tr>
  <tr>
    <td><i>POSTGRES_REQUIRED_VERSION</i></td>
    <td>9.3</td>
    <td>The minimum required Postgres<br> version. The value shown is the<br> default.</td>
  </tr>
  <tr>
    <td><i>POSTGRES_USERNAME</i></td>
    <td>${DATABASE_USERNAME}</td>
    <td>The user name for the Attestation<br> Service database. This should not be<br> changed, as it is set by the<br> <i>DATABASE_USERNAME</i> variable.</td>
  </tr>
  <tr>
    <td><i>PRIVACYCA_DOWNLOAD_PASSWORD</i></td>
    <td></td>
      <td>The password for the PrivacyCA user<br> defined in<br> <i>PRIVACYCA_DOWNLOAD_USERNAME</i>.</td>
  </tr>
  <tr>
    <td><i>PRIVACYCA_DOWNLOAD_USERNAME</i></td>
    <td></td>
    <td>The username used for authenticating<br> Trust Agent hosts. This username and<br> its associated password are entered<br> when installing the Trust Agent on a<br> host so that the Trust Agent can<br> download required certificate<br> information from the Attestation<br> Service server.</td>
  </tr>
  <tr>
    <td><i>TAG_ISSUER_DN</i></td>
    <td>“CN=mtwilson-tag-ca”</td>
    <td>Tag issuer distinguished name.</td>
  </tr>
  <tr>
    <td><i>TAG_PROVISION_EXTERNAL</i></td>
    <td>FALSE</td>
    <td>If set to <b>FALSE</b> (default), the built-in<br> certificate authority is used to sign<br> certificate requests.<br>If set to <b>TRUE</b>, certificate requests<br> are not signed automatically, so that<br> the external certificate authority can<br> sign them instead.</td>
  </tr>
  <tr>
    <td><i>TAG_PROVISION_NOCACHE</i></td>
    <td>TRUE</td>
    <td>If this is set to <b>TRUE</b>, tag provisioning<br> request ignores any existing valid<br> certificates for the specified host and<br> creates a new certificate with the<br> specified selection.<br>If set to <b>FALSE</b>, the most recent<br> existing valid certificate is<br> provisioned, and a new certificate is<br> only created if there is no existing<br> valid certificate for the specified host.</td>
  </tr>
  <tr>
    <td><i>TAG_PROVISION_XML_ENCRYPTION<br>_REQUIRED</i></td>
    <td>FALSE</td>
      <td>Determines whether XML encryption<br> is required.<br>If this is set to <b>FALSE</b>, asset tag<br> provisioning requests using an XML of<br> tag selections can be used without<br> being encrypted.<br>If this value is set to <b>TRUE</b>, only<br> encrypted XMLs are accepted.</td>
  </tr>
  <tr>
    <td><i>TAG_PROVISION_XML_PASSWORD</i></td>
    <td>mypassword</td>
    <td>XML encryption password.</td>
  </tr>
  <tr>
    <td><i>TAG_VALIDITY_SECONDS</i></td>
    <td>31536000</td>
    <td>Tag certificate validity duration in<br> seconds.</td>
  </tr>
  <tr>
    <td><i>TOMCAT_CREATE_SSL_CERT</i></td>
    <td>yes</td>
    <td>A <b>yes</b> value tells the installer to create<br> a new SSL certificate. A <b>no</b> skips the<br> SSL certificate creation. An SSL<br> certificate then needs to be provided.</td>
  </tr>
  <tr>
    <td><i>TOMCAT_REQUIRED_VERSION</i></td>
    <td>7</td>
    <td>The minimum required Tomcat<br> version.</td>
  </tr>
  <tr>
    <td><i>TOMCAT_SSL_CERT_CN</i></td>
    <td>${MTWILSON_SERVER}</td>
    <td>The Common<br>Name (CN) of the SSL<br> certificate MUST contain the IP <br> Address or the hostname<br>of the <br>Intel® CITserver.<br>Use comma-separated values for<br> multiple CN entries (hostname, IP,<br> etc.). This needs to include the IP<br> Addresses for ALL adapters that <br> communicate with Intel® CIT.<br>Using the value of <br>${MTWILSON_SERVER}, 127.0.0.1 <br> and the IP Address for the PXE<br> network for Pull asset tag provisioning <br>(if Pull provisioning is used) is<br> recommended.</td>
  </tr>
  <tr>
    <td><i>WEBSERVER_VENDOR</i></td>
    <td>tomcat</td>
    <td>The application server to be used.<br> Currently the only accepted value is<br> <b>tomcat</b>.</td>
  </tr>
</table>
Several users are created during the Attestation Service installation. Each of these users is created with different roles and permissions for different purposes:

* `MC_FIRST_USERNAME`

    This user is created with full Administrator rights. This user can be used to approve new users, as well as any other task with the Attestation Service. Use this user sparingly.

* `PRIVACYCA_DOWNLOAD_USERNAME`

    This user is created with permissions to create and retrieve TPM passwords, to download the PrivacyCA certificate from the Attestation Service, and to create VM attestations. This user is intended for use when installing the Trust Agent.

* `MTWILSON_TAG_ADMIN_USERNAME`

    This user is created with permissions to create host attestations, as well as all permissions for Asset Tagging. This user is recommended for use with the OpenStack Controller for OpenStack deployments, as it has all required permissions for the OpenStack scheduler plugins and other tasks required for integration.

####5.9.1.2 Configuration Options
These configuration settings are saved in *.properties* files in `/etc/intel/cloudsecurity/`. These files are encrypted by default after installation. These properties can be viewed using the following command:

    mtwilson export-config --in=<path_to_properties_file> --stdout

If no specific `.properties` file is specified, `mtwilson.properties` is used.

To change the value of any configuration setting in `mtwilson.properties`, use the following command:

    mtwilson config <key> <value>

To change the value of any property not in `mtwilson.properties`, decrypt the needed properties file, change the property, and then re-encrypt the file:

    mtwilson export-config --in=<path_to_encrypted_file> --out=<temporary_filename>

Make changes in the temporary file:

    mtwilson import-config --in=<temporary_filename> --out=<path_to_encrypted_file>

>**Note:** The `mtwilson.properties` file is a **master** configuration file. When Attestation Service components start up, properties configured in this file take precedence.

####Table 2. *mtwilson.properties*

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>dbcp.validation.on.borrow=</i></td>
    <td>true</td>
    <td></td>
  </tr>
  <tr>
    <td><i>dbcp.validation.on.return=</i></td>
    <td>false</td>
    <td></td>
  </tr>
  <tr>
    <td><i>dbcp.validation.query=</i></td>
    <td>select 1</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.api.tls.policy.certificate.sha256=</i></td>
    <td>sha256 of the Attestation Service<br>TLS certificate</td>
    <td>sha256 of the Attestation Service TLS certificate.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.url=</i></td>
    <td>https://<i>{AttestationService IP or Hostname}</i>\:8443/mtwilson/v1</td>
    <td>Base URL for v1 APIs.</td>
  </tr>
  <tr>
    <td><i>mtwilson.as.autoUpdateHost=</i></td>
    <td>false</td>
    <td>This setting is for a future feature of the Attestation Service. This setting must be set to <b>false</b>.</td>
  </tr>
  <tr>
    <td><i>mtwilson.as.dek=</i></td>
    <td>Randomly-generated password</td>
    <td>Decryption key used by the Attestation Service to encrypt<br>sensitive connectivity details<br>in the database,<br>such as vCenter administrator passwords.</td>
  </tr>
  <tr>
    <td><i>mtwilson.privacyca.aik.p12.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Password for the Privacy<br>CA Attestation Identity Key (AIK).</td>
  </tr>
  <tr>
    <td><i>mtwilson.privacyca.ek.p12.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Password for the Privacy<br>CA Endorsement Key (EK).</td>
  </tr>
  <tr>
    <td><i>mtwilson.tls.keystore.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Password to the Attestation Service TLS keystore.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Web Service Settings</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.webserver.vendor=</i></td>
    <td>tomcat</td>
    <td>Defines the web service application being used.</td>
  </tr>
  <tr>
    <td><i>tomcat.admin.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Randomly-generated password for the web service<br>account.</td>
  </tr>
  <tr>
    <td><i>tomcat.admin.username=</i></td>
    <td>admin</td>
    <td>Defines the username for a web service account<br>that is used to run Attestation Service components instead of root.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Database Configuration</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mtwilson.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Asset Tag Configuration</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.atag.html5.dir=</i></td>
    <td><i>/usr/share/apache-tomcat-7.0.34/ webapps/mtwilson-portal/tag</i></td>
    <td>The path to the asset tag HTML5 information. By default<br>this is:<i>/usr/share/apache-tomcat-7.0.34/ webapps/mtwilson-portal/tag</i></td>
  </tr>
  <tr>
    <td><i>mtwilson.atag.mtwilson.baseurl=</i></td>
    <td>https://<i>{AttestationService Ip or Hostname}</i>\:8443/mtwilson/v1/ AttestationService/resources/ assetTagCert</td>
    <td>The base URL for<br>Asset Tag APIs. This appears<br>in the following<br>format: https://<i>{AttestationService Ip or Hostname}</i>\:/mtwilson/ v1/AttestationService/resources/ assetTagCert</td>
  </tr>
  <tr>
    <td><i>mtwilson.atag.url=</i></td>
    <td>https://<i>{AttestationService Ip or Hostname}</i>\:8443/mtwilson/v2</td>
    <td>The base URL forAsset Tag API resources. The default value is:<br>https://<i>{AttestationService Ip or Hostname}</i>\:8443/mtwilson/v2</td>
  </tr>
  <tr>
    <td><i>mtwilson.locales=</i></td>
    <td>en-US</td>
    <td>Defines the locale for the Attestation Service language settings. Currently only en-US is supported.</td>
  </tr>
  <tr>
    <td><i>mtwilson.tag.api.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Credentials for a background user used by the Asset Tag service.</td>
  </tr>
  <tr>
    <td><i>mtwilson.tag.api.username=</i></td>
    <td>tagservice</td>
    <td>Credentials for a background user used by the Asset Tag service.</td>
  </tr>
  <tr>
    <td><i>tag.issuer.dn=</i></td>
    <td>CN\=mtwilson-tag-ca</td>
    <td>Distinguished Name to be used in Asset Tag certificates created by the Attestation Service.</td>
  </tr>
  <tr>
    <td><i>tag.provision.autoimport=</i></td>
    <td>true</td>
    <td>If set to <b>true</b> (default), all asset tag certificates are automatically imported to be matched to an appropriate host for tag attestation.<br>If set to <b>false</b>,<br>the certificates are not imported<br>automatically.<br>Attestation of asset tag information depends on the certificate being imported,<br>so Intel recommends that this be set to <b>true</b> for must deployments.</td>
  </tr>
  <tr>
    <td><i>tag.provision.external=</i></td>
    <td>false</td>
    <td>Use external<br>CA instead of the built-in<br>CA. If set to <b>true</b>, certificates are not automatically signed by the Attestation Service CA, and all certificates need to be signed by the external authority<br>instead. Set to <b>false</b> by default.</td>
  </tr>
  <tr>
    <td><i>tag.provision.xml.encryption.password=</i></td>
    <td>password</td>
    <td>Password to decrypt<br>encrypted XML files.</td>
  </tr>
  <tr>
    <td><i>tag.provision.xml.encryption.required=</i></td>
    <td>false</td>
    <td>Determines whether the Attestation Service accepts<br>Asset Tags selections unencrypted. Set to <b>false</b> by default,<br>which enables plain- text XML to be used when generating selections or certificates. If set to <b>true</b>, only properly encrypted<br>XML input is allowed.</td>
  </tr>
  <tr>
    <td><i>tag.validity.seconds=</i></td>
    <td>31536000</td>
    <td>This defines the validity<br>duration for Asset Tag certificates in seconds.</td>
  </tr>
  <tr>
    <td colspan="3"><b>TLS Policy Configuration</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.default.tls.policy.id=</i></td>
    <td>TRUST_FIRST_CERTIFICATE</td>
    <td>Sets the default TLS policy. Can be the name or Universally Unique<br>Identifier (UUID)<br>of a specific<br>shared policy.<br>This policy is used for all APIs that do not specify<br>another TLS policy.</td>
  </tr>
  <tr>
    <td><i>mtwilson.tls.policy.allow=</i></td>
    <td>certificate,certificate-digest, public-key,public-key-digest, TRUST_FIRST_CERTIFICATE, INSECURE</td>
    <td>Comma-separated list of allowed TLS policy types. Possible values are:<br>•certificate<br>•certificate-digest<br>•public-key<br>•public-key-digest<br>•TRUST_FIRST_CERTIFICATE<br>•INSECURE</td>
  </tr>
</table>

####Table 3. *audit-handler.properties* 

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>mountwilson.audit.async</i></td>
    <td>true</td>
    <td>Defines whether to do the auditing in a synchronous manner,<br>or not.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.db.driver</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>JDBC connection driver.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database<br>server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.db.port=</i></td>
    <td>5432</td>
    <td>Database port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.enabled=</i></td>
    <td>true</td>
    <td>Enables or disables auditing.</td>
  </tr>
  <tr>
    <td><i>mountwilson.audit.logunchangedcolumns</i></td>
    <td>false</td>
    <td>Defines whether to log all the columns or just the changed columns for any updates.</td>
  </tr>
</table>

####Table 4. *attestation-service.properties*

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td colspan="3"><b>Database Configuration</b></td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>These settings are used by the attestation service to verify<br>Attestation Identification Key (AIK) quotes. <b>Do not change these settings</b>.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.password=</i></td>
    <td>password</td>
    <td>The database<br>connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.port=</i></td>
    <td>5432</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.user=</i></td>
    <td>root</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Trust Agent Quote Verification</b></td>
  </tr>
  <tr>
    <td><i>com.intel.mountwilson.as.aikqverify.cmd=</i></td>
    <td>aikqverify</td>
    <td></td>
  </tr>
  <tr>
    <td><i>com.intel.mountwilson.as.home=</i></td>
    <td><i>/var/opt/intel/aikverifyhome</i></td>
    <td></td>
  </tr>
  <tr>
    <td><i>com.intel.mountwilson.as.openssl.cmd=</i></td>
    <td>openssl.sh</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="3"><b>SAML Configuration</b></td>
  </tr>
  <tr>
    <td><i>saml.key.alias=</i></td>
    <td>samlkey1</td>
    <td>Alias of the SAML certificate in the SAML keystore.</td>
  </tr>
  <tr>
    <td><i>saml.key.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Password for the SAML certificate in the SAML keystore.</td>
  </tr>
  <tr>
    <td><i>saml.keystore.file=</i></td>
    <td><i>/etc/intel/cloudsecurity/SAML.jks</i></td>
    <td>The path to the SAML keystore<br>in .jks,format.</td>
  </tr>
  <tr>
    <td><i>saml.keystore.password=</i></td>
    <td>Randomly-generated password</td>
    <td>Password to the SAML keystore.</td>
  </tr>
  <tr>
    <td><i>saml.validity.seconds=</i></td>
    <td>3600</td>
    <td>The length of time, in seconds,<br>that a SAML assertion is considered valid.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Performance</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.bulktrust.threads.max=</i></td>
    <td>32</td>
    <td>Bulk trust APIs can get attestation reports from multiple hosts simultaneously. This setting<br>controls the maximum number of concurrent threads<br>that the Attestation Service uses. This value is set at 32 threads by default.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Miscellaneous</b></td>
  </tr>
  <tr>
    <td><i>com.intel.mountwilson.as.trustagent.timeout</i></td>
    <td>600</td>
    <td>Number of seconds<br>that Attestation Service should wait for a response from a Trust Agent.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.url=</i></td>
    <td>https://<i>{AttestationService IP or Hostname}</i>\:8443/mtwilson/v1</td>
    <td>The base URL for the v1 APIs.</td>
  </tr>
  <tr>
    <td><i>mtwilson.as.dek</i></td>
    <td>Randomly-generated password</td>
    <td>The base64 encoded<br>form of the data encryption key. This key is used to encrypt credentials stored in the database that are used to access vCenter and Citrix Xen APIs.</td>
  </tr>
  <tr>
    <td><i>privacyca.server</i></td>
    <td>Hostname or IP Address</td>
    <td>Set the local host's external<br>IP Address or hostname.</td>
  </tr>
</table>

####Table 5. *wlm-service.properties*

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td colspan="3"><b>Database Connection</b></td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database<br>connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database<br>server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as<br>by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
</table>

####Table 6. *management-service.properties*

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>mtwilson.api.baseurl</i></td>
    <td>https://attestation.servername:8443/ mtwilson/v1</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="3"><b>Database</b></td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.baseurl=</i></td>
    <td>https://10.1.71.130:8443/mtwilson/v1</td>
    <td>Base URL for the v1 APIs.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.ssl.policy</i></td>
    <td>TRUST_FIRST_CERTIFICATE</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.ms.biosPCRs=</i></td>
    <td>0;17</td>
      <td>Configures the default<br>PCRs to be used for a future Attestation Service feature.<br><b>DO NOT CHANGE</b>.</td>
  </tr>
  <tr>
    <td><i>mtwilson.ms.bulkmgmt.threads.max</i></td>
    <td>32</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.ms.registration.hostTimeout</i></td>
    <td>600</td>
    <td>Timeout value for bulk host registration in seconds.</td>
  </tr>
  <tr>
    <td><i>mtwilson.ms.vmmPCRs=</i></td>
    <td>18;19;20</td>
    <td>Configures the default<br>PCRs to be used for a future Attestation Service feature.<br><b>DO NOT CHANGE</b>.</td>
  </tr>
  <tr>
    <td><i>mtwilson.privacyca.certificate.file=</i></td>
    <td><i>PrivacyCA.p12.pem</i></td>
    <td>Filename of the Attestation Service Privacy CA certificate in <i>.pem</i> format.</td>
  </tr>
  <tr>
    <td><i>mtwilson.rootca.certificate.file=</i></td>
    <td><i>MtWilsonRootCA.crt.pem</i></td>
    <td>Filename of the Attestation Service Root CA certificate in <i>.pem</i> format.</td>
  </tr>
  <tr>
    <td><i>mtwilson.saml.certificate.file=</i></td>
    <td><i>saml.crt.pem</i></td>
    <td>Filename of the Attestation Service SAML certificate in <i>.pem</i> format.</td>
  </tr>
  <tr>
    <td><i>mtwilson.ssl.required</i></td>
    <td>true</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.tls.certificate.file=</i></td>
    <td><i>ssl.crt.pem</i></td>
    <td>Filename of the Attestation Service TLS certificate in <i>.pem</i> format.</td>
  </tr>
</table>

####Table 7. *mtwilson-portal.properties*

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>mtwilson.api.baseurl=</i></td>
    <td>https://<i>{AttestationService IP or Hostname}</i>:8443/mtwilson/v1</td>
    <td>The base URL for the v1 APIs.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.ssl.policy=</i></td>
    <td>TRUST_FIRST_CERTIFICATE</td>
    <td>Name or UUID of the default TLS Policy<br>to be used when a TLS policy<br>is not specified.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Management Console properties</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.mc.keystore.dir=</i></td>
    <td><i>/var/opt/intel/management-console/ users</i></td>
    <td>Path to users folder for management console user keystores. This property is no longer used as user keystores<br>are now located in the database.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Portal Icon Configuration</b></td>
  </tr>
  <tr>
    <td><i>imagesRootPath=</i></td>
    <td><i>images/</i></td>
    <td>Root path for portal icons.</td>
  </tr>
  <tr>
    <td><i>kvm=</i></td>
    <td><i>images/kvm.png</i></td>
    <td>Path to the icon to display for KVM hosts.</td>
  </tr>
  <tr>
    <td><i>suse=</i></td>
    <td><i>images/suse.png</i></td>
    <td>Path to the icon to display for SuSe hosts.</td>
  </tr>
  <tr>
    <td><i>trustFalse=</i></td>
    <td><i>images/UnTrusted.png</i></td>
    <td>Path to the icon to display for untrusted attestations</td>
  </tr>
  <tr>
    <td><i>trustTrue=</i></td>
    <td><i>images/Trusted.png</i></td>
    <td>Path to the icon to display for trusted attestations.</td>
  </tr>
  <tr>
    <td><i>trustUnknown=</i></td>
    <td><i>images/Unknown.png</i></td>
    <td>Path to the icon to display for unknown attestations.</td>
  </tr>
  <tr>
    <td><i>ubuntu=</i></td>
    <td><i>images/ubuntu.png</i></td>
    <td>Path for the icon to display<br>for Ubuntu hosts.</td>
  </tr>
  <tr>
    <td><i>vmware=</i></td>
    <td><i>images/vmware.png</i></td>
    <td>Path to the icon to display,for VMware hosts.</td>
  </tr>
  <tr>
    <td><i>xen=</i></td>
    <td><i>images/xen.png</i></td>
    <td>Path to the icon to display for Xen hosts.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Session Timeout Settings</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.tdbp.sessionTimeOut=</i></td>
    <td>1800</td>
    <td>Duration in seconds,for the portal,login session,to time out and require a new login.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Page Formatting</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.tdbp.paginationRowCount=</i></td>
    <td>10</td>
    <td>Number of results to display per page.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Trust Dashboard Users Configuration</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.tdbp.keystore.dir=</i></td>
    <td><i>/var/opt/intel/trust-dashboard/users</i></td>
    <td>Path to users folder for Trust Dashboard<br>user keystores. This property<br>is no longer used as user keystores are now located<br>in the database.</td>
  </tr>
  <tr>
    <td colspan="3"><b>Whitelist Portal Properties</b></td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.keyStoreFileName=</i></td>
    <td><i>/etc/intel/cloudsecurity/mw.jks</i></td>
    <td>Deprecated and no longer<br>used.</td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.moduleAttestation=</i></td>
    <td>VMWARE</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.moduleAttestationVersion=</i></td>
    <td>5.1</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.openSourceHyper-Visors=</i></td>
    <td>KVM;Xen</td>
    <td></td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.pagingSize=</i></td>
    <td>8</td>
    <td>Number of results to display<br>per page.</td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.sessionTimeOut=</i></td>
    <td>1800</td>
    <td>Duration in seconds<br>for the portal login session to time out and require a new login.</td>
  </tr>
  <tr>
    <td><i>mtwilson.wlmp.vmwareHypersior=</i></td>
    <td>ESXi</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="3"><b>Database Configuration</b></td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.as.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mc.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mc.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mc.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mc.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mc.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.mc.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mcp.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mcp.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.mcp.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.mcp.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.ms.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.tdbp.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.tdbp.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.tdbp.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.tdbp.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.tdbp.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.tdbp.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
  <tr>
    <td><i>mountwilson.wlmp.db.driver=</i></td>
    <td><i>org.postgresql.Driver</i></td>
    <td>The database connection driver to be used.</td>
  </tr>
  <tr>
    <td><i>mountwilson.wlmp.db.host=</i></td>
    <td>127.0.0.1</td>
    <td>IP Address or hostname<br>of the database server.</td>
  </tr>
  <tr>
    <td><i>mountwilson.wlmp.db.password=</i></td>
    <td>password</td>
    <td>Database password.</td>
  </tr>
  <tr>
    <td><i>mountwilson.wlmp.db.port=</i></td>
    <td>5432</td>
    <td>Database server port.</td>
  </tr>
  <tr>
    <td><i>mountwilson.wlmp.db.schema=</i></td>
    <td>mw_as</td>
    <td>Database schema name (mw_as by default).</td>
  </tr>
  <tr>
    <td><i>mountwilson.wlmp.db.user=</i></td>
    <td>root</td>
    <td>Database username.</td>
  </tr>
</table>

###5.9.2 Trust Agent - Linux
####Table 8. Directory Structure

<table>
  <tr>
    <th>Item</th>
    <th>Default Value</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>Application home directory</td>
    <td><i>/opt/trustagent</i></td>
    <td></td>
  </tr>
  <tr>
    <td>Configuration directories</td>
    <td><i>/opt/trustagent/configuration</i></td>
    <td></td>
  </tr>
  <tr>
    <td>Command-line tools</td>
    <td><i>/opt/trustagent/bin</i></td>
    <td></td>
  </tr>
  <tr>
    <td>Java components</td>
    <td><i>/opt/trustagent/java</i></td>
    <td></td>
  </tr>
</table>

####Table 9. *trustagent.env*

<table>
  <tr>
    <th>Environment Variable</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>AIK_INDEX</i></td>
    <td>Default value is 1. Example:<br>1</td>
    <td></td>
  </tr>
  <tr>
    <td><i>AIK_SECRET</i></td>
    <td>Generated automatically. <br>Example:<br>024c03d1a2cb95b17a491caf480526f7 01fc61c7</td>
    <td>20 hex-encoded bytes.</td>
  </tr>
  <tr>
    <td><i>JAVA_REQUIRED_VERSION</i></td>
    <td>Default: 1.7<br>Possible values: Java version number in the format “major.minor.patch_update”<br>Example: 1.7.0_51</td>
    <td>Trust Agent for Intel® CIT uses features introduced in Java 7, so the minimum<br>value for this setting<br>is 1.7.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_API_PASSWORD</i></td>
    <td>Example: 94i3kPN7bObnJ5Qo</td>
    <td>Password corresponding to <i>mtwilson.api.username</i>.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_API_URL</i></td>
    <td>Example: <br>https://10.1.71.56:8443/mtwilson/v2</td>
    <td>The URL is for v2 APIs directly, because the 2.x Trust Agent does not use v1 APIs.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_API_USERNAME</i></td>
    <td>Example: admin</td>
    <td>Obtain this from the Intel® CIT Attestation Service server; this must be a valid Intel® CIT username with TPM enrollment permission.</td>
  </tr>
  <tr>
    <td><i>MTWILSON_TLS_CERT_SHA256</i></td>
    <td>No default value.</td>
    <td>Obtain SHA256 from the Intel® CIT Attestation Service server:<br><i>sha256sum /etc/intel/cloudsecurity/ssl.crt</i></td>
  </tr>
  <tr>
    <td><i>REGISTER_TPM_PASSWORD=y</i></td>
    <td>REGISTER_TPM_PASSWORD=y</td>
    <td>This environment variable is used for registering the TPM Owner Password<br>with the Intel® CIT Attestation Server so that once the,asset tag is provisioned, the password<br>is not needed.</td>
  </tr>
  <tr>
    <td><i>TPM_OWNER_SECRET</i></td>
    <td></td>
    <td>20 hex-encoded bytes. This can be used to preserve the TPM Owner Secret between installations so that TPM ownership<br>does not need to be reset for a re-installation.<br><b>Note:</b> If the OS is re-installed, the file <i>/var/lib/tpm/system.data</i> contains sealed persistent TPM secrets unique to the TPM owner and needs to be preserved from just before the old OS is wiped and replaced immediately after <b>trousers</b> is re-installed in the new OS.</td>
  </tr>
  <tr>
    <td><i>TPM_QUOTE_IPV4</i></td>
    <td>Default: true</td>
    <td>When enabled<br>(not set or set to <b>true</b>) causes the challenger's nonce to be extended with the IP Address of the trusted host for quoting<br>to,prevent quote relay attacks. This is a new feature<br>in Intel® Cloud Integrity<br>Technology 2.x; the Intel® Cloud<br>Integrity Technology<br>1.x,equivalent is for this setting<br>to be disabled (set to <b>false</b>).</td>
  </tr>
  <tr>
    <td><i>TPM_SRK_SECRET</i></td>
    <td>Constant value.<br>Example: 00000000000000000000</td>
    <td>Many tools assume this well-known SRK comprised of 20 zero bytes.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_KEYSTORE_PASSWORD</i></td>
    <td>Generated automatically. <br>Example: 9JF7+HhpMUM_</td>
    <td>The password used to access the <i>trustagent.jks</i> file with the keytool.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_LOGIN_PASSWORD</i></td>
    <td>User-specified</td>
    <td>By default,<br>the Trust Agent credentials are randomly<br>generated automatically during installation. This optional<br>property allows<br>the administrator to define their own username/ password.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_LOGIN_REGISTER</i></td>
    <td>true</td>
    <td>The Trust Agent requires authentication for API access. Setting this option<br>to <b>true</b> causes<br>the Trust Agent, during installation, to pre-register its authentication credentials with the Attestation Service. By pre-registering the credentials, no credentials need to be provided by the user when whitelisting or registering the host.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_LOGIN_USERNAME</i></td>
    <td>User-specified</td>
    <td>By default,<br>the Trust Agent credentials are randomly<br>generated automatically during installation. This optional<br>property allows<br>the administrator to define their own username/ password.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_PASSWORD</i></td>
    <td>No<br>default value.,Possible values: Any combination of printable<br>characters.</td>
    <td>The password used to encrypt<br>and decrypt the <i>trustagent.properties</i> file. This password must be exported in an environment variable for the Trust Agent to use it.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_TLS_CERT_DN</i></td>
    <td>Possible values:<br>Valid X509 distinguished name with commas separating the parts.<br>For example.<br>CN=trustagent,OU=DCG,O=Intel, L=Folsom,C=US,Default: CN=trustagent</td>
    <td>Determines the subject<br>name of the Trust Agent's TLS certificate.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_TLS_CERT_DNS</i></td>
    <td>Generated automatically. Comma- separated list of all IP Addresses used by the host.</td>
    <td>These names are added as subject alternative names on the Trust Agent's<br>TLS certificate. By default,<br>all names in <i>/etc/hosts</i> corresponding to local IP Addresses<br>are used. If not specified, the installer<br>performs a reverse<br>DNS lookup for all IP Addresses<br>found in the <i>ifconfig</i> output. In some environments this can cause a delay during installation. Manually specifying the subject<br>names can eliminate this delay.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_TLS_CERT_IP</i></td>
    <td>Generated automatically.,Possible values: Comma-separated list of IP Addresses.</td>
    <td>These addresses are added as subject alternative names on the Trust Agent's<br>TLS certificate. By default,<br>all IP Addresses<br>shown in the ifconfig<br>output are used.</td>
  </tr>
</table>

####Table 10.  */opt/trustagent/configuration/trustagent.properties*

<table>
  <tr>
    <th>Configuration Key</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>aik.secret=</i></td>
    <td>Generated automatically.<br>Example:<br>024c03d1a2cb95b17a491caf480526f7 01fc61c7</td>
    <td>20 hex-encoded bytes.</td>
  </tr>
  <tr>
    <td><i>binding.key.secret=</i></td>
    <td>dcb272b851a853a0f51d085fb0640a156 8af2fe7</td>
    <td></td>
  </tr>
  <tr>
    <td><i>hardware.uuid=</i></td>
    <td>00886B98-994D-E411-906E-,0017A4403562</td>
    <td>Host<br>hardware UUID.<br><b>Do not change this value</b>.</td>
  </tr>
  <tr>
    <td>mtwilson.api.password=</td>
    <td>password</td>
    <td>Password corresponding to <i>mtwilson.api.username</i>.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.url=</i></td>
    <td>https://<i>{Attestation Service IP or Hostname}</i>\:8443/mtwilson/v2</td>
    <td>The URL is for v2 APIs directly<br>because the 2.x<br>Trust Agent does not use v1 APIs.</td>
  </tr>
  <tr>
    <td><i>mtwilson.api.username=</i></td>
    <td>Example: admin</td>
    <td>Obtain this from the Intel® CIT Attestation Service server.<br>This must be a valid username<br>with TPM enrollment permission.</td>
  </tr>
  <tr>
    <td><i>mtwilson.tls.cert.sha256=</i></td>
    <td>c5b85d90e13d4258f013023854c9664c0,dc327af</td>
      <td>20 hex-encoded bytes. Obtain<br>this from the Attestation Service server:<br><i>sha256sum /etc/intel/cloudsecurity/ssl.crt</i></td>
  </tr>
  <tr>
    <td><i>signing.key.secret=</i></td>
    <td>68a426fd332058a21189944220da540b,1fbc5710</td>
    <td></td>
  </tr>
  <tr>
    <td><i>tpm.owner.secret=</i></td>
    <td>424c6f724ac9d23f52cb97ef63ec12e62c 893c30</td>
    <td>20 hex-encoded bytes. This can be used to preserve the TPM Owner Secret<br>between installations so that TPM ownership<br>does not need to be reset for a re- installation.<br><b>Note:</b><br>If the<br>OS is re-installed, the file <i>/var/lib/tpm/system.data</i> contains sealed persistent TPM secrets<br>unique to the TPM owner and needs to be preserved from just before the old OS is wiped and replaced immediately after <b>trousers</b><br>is re-installed in the new OS.</td>
  </tr>
  <tr>
    <td><i>tpm.srk.secret=</i></td>
    <td>00000000000000000000</td>
    <td>Many tools assume this well-known SRK comprised of 20 zero bytes.</td>
  </tr>
  <tr>
    <td><i>trustagent.keystore.password=</i></td>
    <td>Generated automatically. Example: 9JF7+HhpMUM_</td>
    <td>The password used to access<br>the <i>trustagent.jks</i> file with the keytool.</td>
  </tr>
  <tr>
    <td><i>trustagent.tls.cert.dn=</i></td>
    <td>CN\=trustagent</td>
    <td>This setting determines the subject name of the Trust Agent's<br>TLS certificate.</td>
  </tr>
  <tr>
    <td><i>trustagent.tls.cert.dns=</i></td>
    <td>Generated automatically Comma- separated list of all hostnames<br>used by the host.</td>
      <td>These names are added as subject<br>alternative names on the Trust Agent's<br>TLS certificate. By default, all names in <i>/etc/hosts</i> corresponding to local IP Addresses are used. If not specified, the installer performs<br>a reverse DNS lookup for all IP Addresses found in the <i>ifconfig</i><br>output. In some environments this can cause a delay during<br>installation. Manually specifying the subject names<br>can eliminate this delay.</td>
  </tr>
  <tr>
    <td><i>trustagent.tls.cert.ip=</i></td>
    <td>Generated automatically.<br>Possible values: Comma-separated list of IP Addresses.</td>
    <td>These addresses are added as subject alternative names on the Trust Agent's<br>TLS certificate. By default,<br>all IP Addresses shown in the <i>ifconfig</i> output are used.</td>
  </tr>
</table>

###5.9.3 Trust Agent - Windows

**Note:**	The default installation path for Windows Trust Agent is `C:\Program Files (x86)\Intel\TrustAgent`. This path can be changed during installation.

####Table 11. Directory Structure

<table>
  <tr>
    <th>Item </th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>Application home directory</td>
    <td><i>C:\Program Files (x86)\Intel\TrustAgent</i></td>
    <td></td>
  </tr>
  <tr>
    <td>Configuration directories</td>
    <td><i>C:\Program Files (x86)\Intel\TrustAgent\configuration</i></td>
    <td></td>
  </tr>
  <tr>
    <td>Command-line tools</td>
    <td><i>C:\Program Files (x86)\Intel\TrustAgent\bin</i></td>
    <td></td>
  </tr>
  <tr>
    <td>Java components</td>
    <td><i>C:\Program Files (x86)\Intel\TrustAgent\java</i></td>
    <td></td>
  </tr>
</table>

####Table 12.  *trustagent.env*

<table>
  <tr>
    <th>Environment Variable</th>
    <th>Default Value or Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_ADMIN_PASSWORD</i></td>
    <td>User-specified</td>
    <td>By default,<br>the Trust Agent credentials are randomly<br>generated automatically during installation. This optional<br>property allows<br>the administrator to define<br>their own username/ password.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_ADMIN_REGISTER</i></td>
    <td>true</td>
    <td>The Trust Agent requires authentication for API access. Setting this option to <b>true</b> causes<br>the Trust Agent, during installation, to pre-register its authentication credentials with the Attestation Service. By pre-registering the credentials, no credentials need to be provided by the user when whitelisting or registering the host.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_ADMIN_USERNAME</i></td>
    <td>User-specified</td>
    <td>By default <br>the Trust Agent credentials are randomly<br>generated automatically during installation. This optional<br>property allows<br>the administrator to define<br>their own username/ password.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_KEYSTORE_PASSWORD</i></td>
    <td>Generated automatically. <br>Example: 9JF7+HhpMUM_</td>
    <td>The password used to access the <i>trustagent.jks</i> file with the keytool.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_PASSWORD</i></td>
    <td>No<br>default value.<br>Possible values: Any combination of printable<br>characters.</td>
    <td>The password used to encrypt<br>and decrypt the <i>trustagent.properties</i> file.<br>This password must be exported in an environment variable for the Trust Agent to use it.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_TLS_CERT_DN</i></td>
    <td>Possible values:<br>Valid X509 distinguished name with commas separating the parts.<br>For example.<br>CN=trustagent,OU=DCG,O=Intel, L=Folsom,C=US<br>Default: CN=trustagent</td>
    <td>Determines the subject<br>name of the Trust Agent's TLS certificate.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_TLS_CERT_DNS</i></td>
    <td>Generated automatically. Comma- separated list of all IP Addresses used by the host.</td>
    <td>These names are added as subject alternative names on the Trust Agent's<br>TLS certificate. By default, all names in <i>/etc/hosts</i> corresponding to local IP Addresses<br>are used. If not specified, the installer performs a reverse<br>DNS lookup for all IP Addresses found in the <i>ifconfig</i> output. In some environments this can cause a delay during installation. Manually specifying the subject<br>names can eliminate this delay.</td>
  </tr>
  <tr>
    <td><i>TRUSTAGENT_TLS_CERT_IP</i></td>
    <td>Generated automatically.<br>Possible values: Comma-separated list of IP Addresses.</td>
    <td>These addresses are added as subject alternative names on the Trust Agent's TLS certificate. By default,all IP Addresses<br>shown in the <i>ifconfig</i> output are used.</td>
  </tr>
</table>

##5.10 Security Configuration
The Attestation Service uses the Apache* Shiro* access control framework. Background information on Apache Shiro can be found on the project website [https://shiro.apache.org/web.html](https://shiro.apache.org/web.html). This section describes how Apache Shiro is used in the Attestation Service and how to configure authentication and authorization.

Authentication and authorization in the Attestation Service are configured in the `shiro.ini` file, located in
`/etc/intel/cloudsecurity`. The default `shiro.ini` configuration, shown below, defines a series of realms and authentication filters, and then applies the filters to various URL patterns. A realm is the source of authentication information, for example the hashed password table. An authentication filter examines each incoming request and determines if it knows how to parse it to obtain the client's credentials and pass them on to the corresponding realm to obtain the authentication information corresponding to the client's credentials. The credentials (authorization token) are evaluated against the authentication information to determine if the password is correct, or if the request signature was can be verified with a known X059 certificate.

Every authentication filter has a chance to look at the request. If no credentials are provided that the filter recognizes, the filter ignores that request and the next filter is checked. However, if credentials are provided that are recognized by the filter but the credentials cannot be validated, the filter rejects the request. This means that when configuring trusted IP Addresses for clients to connect without authentication, if the clients provide incorrect HTTP BASIC or HTTP X509 Authorization credentials, their request is rejected even though it is coming from a trusted IP Address.

>**Note:** All requests from a hostname or IP Address listed in `iniHostRealm.allow` are allowed without any authentication or user role application. This option is commented out by default. Use only with caution.

Following is a sample of `shiro.ini` as configured in the Attestation Service:

    # shiro configuration
    # Reference: https://shiro.apache.org/authentication.html [main]
    ssl.enabled = true ssl.port = 8443

    jdbcDataSource=com.intel.mtwilson.shiro.jdbi.JdbcDataSource

    jdbcPasswordRealm=com.intel.mtwilson.shiro.jdbi.JdbcPasswordRealm 
    passwordMatcher=com.intel.mtwilson.shiro.authc.password.PasswordCredentialsMatcher 
    jdbcPasswordRealm.credentialsMatcher=$passwordMatcher

    jdbcCertificateRealm=com.intel.mtwilson.shiro.jdbi.JdbcCertificateRealm 
    certificateMatcher=com.intel.mtwilson.shiro.authc.x509.X509CredentialsMatcher 
    jdbcCertificateRealm.credentialsMatcher=$certificateMatcher

    iniHostRealm=com.intel.mtwilson.shiro.authc.host.IniHostRealm
    #iniHostRealm.allow=127.0.0.1 
    hostMatcher=com.intel.mtwilson.shiro.authc.host.HostCredentialsMatcher 
    iniHostRealm.credentialsMatcher=$hostMatcher

    authcStrategy = com.intel.mtwilson.shiro.LoggingAtLeastOneSuccessfulStrategy

    securityManager.realms = $iniHostRealm, $jdbcCertificateRealm, $jdbcPasswordRealm 
    securityManager.authenticator.authenticationStrategy = $authcStrategy

    authcPassword=com.intel.mtwilson.shiro.authc.password.HttpBasicAuthenticationFilter 
    authcPassword.applicationName=Mt Wilson
    authcPassword.authcScheme=Basic authcPassword.authzScheme=Basic

    authcX509=com.intel.mtwilson.shiro.authc.x509.X509AuthenticationFilter 
    authcX509.applicationName=Mt Wilson

    # this host filter is an including filter - if any host matches this list it
    # will be granted access, but if it doesn't match this list it will be ignored
    # and have an opportunity to authenticate with x509 or password  
    hostAllow=com.intel.mtwilson.shiro.authc.host.HostAuthenticationFilter

    [urls]
    # the first match wins so order is important
    # /path/* will match /path/a and /path/b but not /path/c/d
    # /path/** will match /path/a and /path/b and also /path/c/d
    # /v2/login is a real resource in mtwilson-shiro-ws-v2 but /v2/logout is a
    # virtual resource handled by shiro's logout filter
    /v2/login = anon
    /v2/logout = logout
    /v1/ManagementService/resources/ca/** = ssl
    /v1/ManagementService/resources/apiclient/register = ssl        
    /v1/ManagementService/resources/i18n/locales = ssl
    /v2/version = ssl
    /v2/rpc/register-user-with-certificate = ssl
    /v2/ca-certificates/root = ssl
    /v2/ca-certificates/saml = ssl
    /v2/ca-certificates/privacy = ssl
    /v1/** = ssl, hostAllow, authcX509, authcPassword, perms
    /v2/** = ssl, hostAllow, authcX509, authcPassword, perms
    /static/** = anon

###5.10.1 Attestation Service
####5.10.1.1 Encrypting the Configuration Files

The Attestation Service configuration files are encrypted by default. The following commands can be used to decrypt or re-encrypt the files. In the samples below, Linux file paths are shown. The same commands are used with the Trust Agent for Microsoft Windows.

1. (Optional) Set the configuration file password (MTWILSON_PASSWORD).

        $ export MTWILSON_PASSWORD="password"
    This step is optional. By default, this password is randomly generated and configured during the Attestation Service installation. The password is automatically imported when executing Attestation Service commands using either the **root** (for Linux) / **Administrator** (for Windows) or **mtwilson** OS user accounts.
2.	Ensure that all changes to be made to the `.properties` files in `/etc/intel/cloudsecurity` have already been made before proceeding.
3.	Encrypt the files (each `.properties` file must be encrypted and decrypted individually).

        $ mtwilson import-config --in=/etc/intel/cloudsecurity/attestation- 
        service.properties	--out==/etc/intel/cloudsecurity/attestation- 
        service.properties
4.	To edit the `.properties` files again later, decrypt them using the following command:

        $ mtwilson export-config --in=/etc/intel/cloudsecurity/attestation- 
        service.properties	--out==/etc/intel/cloudsecurity/attestation- 
        service.properties
    The files can now be edited normally, and **Step 1** through **Step 3** can be repeated to re-encrypt the files. The **ImportConfig** and **ExportConfig** commands have the following additional options:
    
    * To see/export the contents of the encrypted configuration file without replacing it, use the **--stdout** option:

            $ mtwilson export-config --in=/etc/intel/cloudsecurity/mtwilson.properties
 
            --stdout

    * To export the contents of the encrypted configuration file to another file, use the **--out** option:
  
            $ mtwilson export-config --in=/etc/intel/cloudsecurity/mtwilson.properties
            --out=outputfilename.properties.

    * To import/encrypt a configuration file from another source like a pipe, use the **--stdin** option:
  
            $ cat editable.properties | mtwilson export-config --out=/etc/intel/cloudsecurity/ 
            mtwilson.properties --stdin.
    * To import/encrypt a configuration file from another file, use the **--in** option:

            $ mtwilson import-config --in=inputfilename.properties --out=/etc/intel/ 
            cloudsecurity/mtwilson.properties --in=inputfilename.properties.

    * (Optional) By default, the `MTWILSON_PASSWORD`variable is used, and this variable is stored in
`/opt/mtwilson/configuration/.mtwilson_password`. The password is randomly generated during installation, and it is not recommended to change the password. However, if a variable other than `MTWILSON_PASSWORD` is used, users can specify the name of that variable with the
**--env-password** option like this:

            --env-password=MY_OTHER_VARIABLE
 
         and this can be done for both import and export. Note that the value you supply here is the name of the variable, not the password itself. For example:

            export OTHER_PASSWORD=changeit

            mtwilson import-config --in=/etc/intel/cloudsecurity/mtwilson.properties
            --out=/etc/intel/cloudsecurity/mtwilson.properties --env-password=OTHER_PASSWORD

            mtwilson export-config --in=/etc/intel/cloudsecurity/mtwilson.properties
            --out=/etc/intel/cloudsecurity/mtwilson.properties --env-password=OTHER_PASSWORD

    * If users do not provide the **--env-password** parameter, the default environment variable
`MTWILSON_PASSWORD` is used. If users specify a variable but it is empty, or if users do not specify
**-- env-password** and `MTWILSON_PASSWORD` is not set, users are prompted for the password.

            mtwilson setup ImportConfig /etc/intel/cloudsecurity/mtwilson.properties

    >**Note:** The Attestation Service Java process needs the encryption password variable resident in memory before the JVM loads. This is handled by default for the *MTWILSON_PASSWORD* variable stored in */opt/mtwilson/configuration/.mtwilson_password*. Custom configuration is needed to ensure any other variable is loaded before the JVM starts on system      boot. Otherwise, the variable needs to be manually set before starting the        Attestation Service services. Using an alternate variable is supported but strongly not recommended.

    * Cannot get password from environment variable 'OTHER_PASSWORD' specified by option 'env- password'
  
            You must protect the Mt Wilson Encrypted Configuration File with a password. Password: Password (again):

This means that the value of `MTWILSON_PASSWORD` or its substitute MUST be set before the JVM loads, including at system startup. If this environment variable is not set at system boot before the JVM is started, the Attestation Service services do not start unless manually restarted using the **mtwilson restart** command and the user on the Attestation Service console then is prompted for the password as follows:

    Cannot get password from environment variable 'OTHER_PASSWORD' specified by option 
    'env-password'
    A password is required to unlock the Mt Wilson Encrypted Configuration File. 
    Password

####5.10.1.2 Changing the Database Password
The Attestation Service includes a command-line utility to automatically change the database password and update all related Attestation Service properties files. The command is:

    mtwilson change-db-pass

This utility prompts for the new password, and automatically updates the database password in PostgreSQL as well as all of the `.properties` files. If the .properties files have been encrypted, the command automatically handles decryption and re-encryption as long as the appropriate encryption password variable (`$MTWILSON_PASSWORD` by default) has been set. The encryption password is only required if encryption is being used.
 
###5.10.2 Trust Agent

####5.10.2.1 Encrypting the Trust Agent Configuration Files
By default, the Trust Agent configuration `.properties` files are encrypted during installation. To view the contents of any Trust Agent .properties file, use the following commands:

View only:

    tagent export-config --stdout

Decrypt:

    tagent export-config --in=<path_to_encrypted_file> --out=<path_to_temp_file>

Encrypt:

    tagent import-config --in=<path_to_temp_file> --out=<path_to_encrypted_file>

##5.11 High Availability Guidelines

###5.11.1 Attestation Service
To maximize service availability in an environment where hypervisor-level high availability or fault tolerance solutions are impractical, unavailable, or insufficient, Intel recommends using a redundancy model featuring two (or more) Intel® Cloud Integrity Technology Attestation Server instances running on separate hosts accessing the same external database with traffic directed by a reverse-proxy server.

>**Note:** The shared database server should be configured for redundancy as well. However, database server configuration is beyond the scope of this document.

In this configuration, if one of the Attestation Servers becomes unavailable for any reason, the reverse- proxy automatically fails over to another remaining Attestation Server. Since both instances are accessing a shared database, there is no loss of data in the case of a failover, and there is no manual intervention required after the failed server is brought back on-line.

The instructions below define a sample configuration using the NginX* reverse proxy and two Attestation Server instances. These instructions can be adapted to similar alternative solutions. For example, shared storage or block-level file replication could be used to keep Attestation Server components and configurations synchronized across multiple servers. The key requirements for redundant Attestation Servers are:

* A shared database (whether this is external, or a replicated database across the Attestation Service servers).

* Some form of reverse proxy or other method of sharing a single IP Address or hostname across all Attestation Server instances. If the portal will be used, sessions must be “sticky” or the session information otherwise preserved so that users are not logged out every time they're redirected to a new back-end instance.

* Identical keys, certificates, and other secrets on all Attestation Server instances so that they can all use the same credentials to access the database, and so that the TLS certificate used by the web services remains identical. These include passwords and secrets defined in the various `.properties` files in the Attestation Service configuration directory, all of the certificates and keys in that directory, the TLS certificate for the web server, and the configuration files for the web server.

![](https://01.org/sites/default/files/users/u29489/attestation_diagram.jpg)

####5.11.1.1 Prerequisites
Following are the prerequisites:

* Separate database server (MySQL or PostgreSQL are supported).
* An additional server running Ubuntu Linux to run the NginX reverse-proxy service (other solutions are also possible).

####5.11.1.2 Deployment Instructions
Following are the deployment instructions:

1.	Deploy two (or more) separate Attestation Server instances on separate host servers.

    Use a shared IP Address or hostname for the Attestation Server IP when setting up all Attestation Servers. The first installation performed configures the secrets, certificates, keys, and users that are later copied to all of the other instances. Subsequent installations throws errors during user creation, as they attempt to create users that already exist; this is normal and expected.
2.	In the *mtwilson.env* installation answer file, configure the IP Address, port, and logon credentials for the external database server as well as the port and logon credentials and the database name.

    Remember, the database schema and a valid user with rights over this database must be created on the database server prior to running the Attestation Server installation, and must be configured to enable connections from all redundant Attestation Servers. Refer to [Section 5.6](#56-database-configuration-for-remote-database-servers) for remote database configuration instructions. The Attestation Server installer automatically creates the required database tables on the remote server.
3.	Copy the SSL certificate from the first Attestation Server to the other(s).
   
     `/opt/mtwilson/share/apache-tomcat-7.0.34/ssl/.keystore`
4.	Copy the full contents of the `/etc/intel/cloudsecurity/` folder from the first Attestation Server to the other(s).
5.	After deploying each of the Attestation Server instances, verify that the portals for each are functioning.

6.	On the reverse-proxy server, run the following command:

        $ apt-get install nginx

7.	Create or modify the *default.conf* configuration file:

        $ nano /etc/nginx/conf.d/default.conf
    Edit the file as follows:

        upstream mtwilson {
            server <Mt Wilson Server 1 IP>:<port>max_fails=1 fail_timeout=30s; 
            server <Mt Wilson Server 2 IP>:<port>backup;
        }

        server {
	        listen	<IP Address of NginX Server>:<port>; 
                server_name	<DNS Name of NginX Server>;
	
	        access_log  /var/log/nginx/mtwilsonHA.log; 
	        error_log  /var/log/nginx/mtwilsonHA.error.log;
	
	        ## send request back to mtwilson ## location / {
	        proxy_pass http://mtwilson/;
	        proxy_next_upstream error timeout invalid_header http_500 http_502 
	        http_503 http_504;
	        }
        }

    Consider the following:

    * The upstream section allows for the declaration of the Attestation Servers to be used with the reverse proxy, as well as configuration of when each of the servers is used. In this configuration, one server is set to be the primary, and a second server is set to be the backup. Note that all traffic goes to the primary server, and the server labeled backup is only used if the other server has been flagged as failed. This is done to preserve session information when using the Attestation Service portal.

    * A failure is triggered when an HTTP request times out. In this case, the `max_fails=1` variable sets a single timeout to trigger a failure. This can be set higher, but doing so increases the amount of time before a failure is detected and remediated. The `fail_timeout=30s` variable tells NginX to leave a server flagged as failed for 30 seconds before trying again. Increasing this value can improve performance slightly when a failover has occurred (as every new request more than 30 seconds since the last failed flag re-attempts the primary server and thus has to wait for a timeout), but also delay the automatic fail-back to the primary server once it is recovered.

    * As an alternative to the active/passive configuration, the `ip_hash` line can be added to the beginning of the upstream section. Note that if `ip_hash` is used, remove the `max_fails`, `fail_timeout`, and `backup` arguments. This causes NginX to direct incoming traffic to an
    Intel® CIT server in the upstream list based on a hash of the requesting machine's IP Address.
    In this way, NginX can perform load balancing. Requests are divided evenly across all servers in the list, or the weight argument can be added to determine load ratios.

    * The `listen` and `server_name` variables tell NginX which specific IP and port to listen on and forward. Requests sent to other ports are not forwarded and receives a default NginX page. This can be configured to be a different page if desired. For more information, refer to the documentation for NginX at [http://nginx.org/en/docs/](http://nginx.org/en/docs/).

    * The `proxy_pass` setting tells NginX to forward all requests matching the syntax http://<listening IP/ name and port>/ to the Attestation Server setting declared in the upstream section.
8.	Restart the NginX service.

        $ service nginx restart

At this point, it should be possible to point a browser to the Attestation Server portal URLs, but substituting the Attestation Server IP/DNS name with the NginX server's IP/DNS name. NginX automatically forwards the URLs to the appropriate Attestation Server, and the services can be used normally.

####5.11.1.3 Failover
If a failover to the backup server should occur, there is a brief waiting period (approximately 5-10 seconds) as NginX waits for the timeout and flags the primary as failed. If a user is in the middle of accessing the web portals during this time, they are redirected to the login screen and receive an error that says their session has timed out. Once they log in again, Attestation Server begins functioning normally.

#6.0 Uninstallation

##6.1 Attestation Service
To remove all data from the database, execute the following command:

    mtwilson erase-data

To delete all users from the database, execute the following command:

    mtwilson erase-users --all`

>**Note:** Removing the database contents and user information from the Attestation Service is irreversible.

To uninstall Attestation Service executables and configuration, execute the following command:

    mtwilson uninstall

##6.2 Trust Agent
>Warning:  Re-installing the Trust Agent generates a new binding key, if the VM Privacy use case is enabled. Be sure to re-register the Trust Agent host in the Attestation Service after
re-installation to ensure the binding key is also updated.

###6.2.1 Uninstalling the Linux Trust Agent
To fully uninstall the Trust Agent and all subcomponents, execute the following command:

    tagent uninstall

If the Trust Agent is re-installed after uninstallation, be sure to delete and re-register the host in the Attestation Service to ensure that all keys and signatures are updated.

###6.2.2 Uninstalling the Windows Trust Agent
The Windows Server 2012 Trust Agent can be uninstalled from **Control Panel > Program Files**. Windows Hyper-V server can be uninstalled by executing:

    Uninstall.exe

from the directory in which the Windows Trust Agent was installed. Executing the following command also un-installs the Windows Trust Agent:

    tagent uninstall

#7.0 Troubleshooting Guide
The following commands can be used to assist in any troubleshooting.

####Table 13.  Troubleshooting Commands
<table>
  <tr>
    <th>Command / Path</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><i>/op/mtwilson/share/apache-tomcat-7.0.34/logs/catalina.out,(Tomcat)</i></td>
    <td>Path for Attestation Server<br>service log file.</td>
  </tr>
  <tr>
    <td><i>/tmp/mtwilson-install.log</i></td>
    <td>Path for Attestation Server installer log file.<br><b>Note:</b> Default is configured by INSTALL_LOG_FILE in the <i>mtwilson.env</i> file).</td>
  </tr>
  <tr>
    <td>$ mtwilson fingerprint</td>
    <td>Display the keys and certificates.</td>
  </tr>
  <tr>
    <td>$ mtwilson setup</td>
    <td>Reconfigure the IIntel® CIT certificates and credentials.<br><b>Note:</b> Only if previously deleted.<br>Does not overwrite existing.</td>
  </tr>
  <tr>
    <td>$ mtwilson status</td>
    <td>Check the status of the Intel® CIT processes.</td>
  </tr>
  <tr>
    <td>$ mtwilson tomcat-restart</td>
    <td>Restart the Tomcat application server.</td>
  </tr>
  <tr>
    <td>$ mtwilson tomcat-stop</td>
    <td>Stop the Tomcat application server.</td>
  </tr>
  <tr>
    <td>$ mtwilson uninstall</td>
    <td>Uninstall Intel® CIT.</td>
  </tr>
  <tr>
    <td>$ mtwilson version</td>
    <td>Check the currently running Intel® CIT version.</td>
  </tr>
  <tr>
    <td>$ mtwilson-portal setup</td>
    <td>Reconfigure only the admin credentials for the portal.</td>
  </tr>
  <tr>
    <td>$ reboot</td>
    <td>Restart the Intel® CIT virtual machine.</td>
  </tr>
</table>

#8.0 TXT/TPM Prerequisites and Activation
Detailed information on supported server platforms, white papers, and activation guides can be found at:

[http://intel.com/txt](http://intel.com/txt)

The server support matrix is an up-to-date list of server models that fully meet all Trusted Computing requirements. In some cases, these servers need to be specifically ordered with a Trusted Platform Module. In other cases, a TPM may be included by default. Consult your OEM vendor to ensure your servers include a TPM.

TPMs can be retrofitted to existing servers. Consult your server OEM vendor to determine if this is supported by your OEM and for instructions.

TPMs must be correctly provisioned by the server OEM to function properly. Installing a TPM purchased directly from a third party to retrofit is not recommended.


##8.1 Trusted Boot Provisioning 
Once TXT/TPM are enabled and activated, the host OS must be configured for Trusted Boot. By default, the underlying TXT/TPM hardware measures the BIOS MLE PCRs (0-17). However, PCRs 18 and up require the following:

* Verify the TPM driver in case of TPM2.0
* Booting using the tboot package.
* The trousers package to talk to the TPM.
* The Intel® Cloud Integrity Technology patched version of the 

TPM Tools package in order to work correctly with the Trust Agent. This is a prerequisite step for configuring the Trust Agent on any Linux host.

> **Note:**	The install-patched-tpm-tools.bin tool is needed for Linux Nodes running Trust Agent.
		
> **Note:**	For TPM 2.0, newer version of BIOS or SINIT ACM file might be required. 

**Enable/Verify TPM 2.0 driver in the OS (Linux Only).**

1.	Check if /dev/tpm0 exist. if yes, proceed to install tboot, otherwise follow the instructions below:

	>**Note:** Sometimes tpm2.0 driver is not loaded by the default OS installation. Following are the steps to enable TPM 2.0 driver.

2.	Edit `/etc/default/grub` to add the parameter `tpm_tis.force=1` at the end of the line `GRUB_CMDLINE_LINUX`
3.	For example: 
	
	**RHEL:**

		GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=rhel/root rd.lvm.lv=rhel/swap rhgb quiet tpm_tis.force=1"

	**Ubuntu:**

		GRUB_CMDLINE_LINUX_DEFAULT="tpm_tis.force=1"
		GRUB_CMDLINE_LINUX="" 

4. Update grub 

	**RHEL:**

		# grub2-mkconfig -o /boot/grub2/grub.cfg

	**Ubuntu:**
		
		# update-grub
5.	Reboot



###8.1.1 Linux (TPM 1.2) - Ubuntu
Before to install be sure to update your OS. 

		# apt-get update

##### Prerequisites Packages Installation

1. Install the following packages. 

	 	# apt-get install tboot
		# apt-get install trousers
		# apt-get install trousers-dbg

2. If you want to use kvm execute the following command:

		# apt-get install kvm qemu-kvm libvirt-bin virtinst bridge-utils virt-manager
	To ensure kvm is correctly installed run:
        
        # virsh version
	You should get something like this:

        Compiled against library: libvirt 1.2.2
        Using library: libvirt 1.2.2
        Using API: QEMU 1.2.2
        Running hypervisor: QEMU 2.0.0
3. Put the install-patched-tpm-tools.bin in the root directory, give it execution rights and execute it:
		
	    # chmod +x install-patched-tpm-tools.bin
        # ./install-patched-tpm-tools.bin

    >**Note:** You can find the `tpm-patched-tools` binary in the following location: `opencit-contrib/cit-patched-tpm-tools/target`

**Updating GRUB Menu**

1. Update grub. 

		# update-grub

2. Make a backup copy of `/etc/default/grub`:

        # cp /etc/default/grub /etc/default/grub.bak

3. Edit the file using vim or the text editor of your choice:

        # nano /etc/default/grub
4. Find the line that contains:

        GRUB_DEFAULT=0
	Change it to:

        GRUB_DEFAULT=saved
5. Add a new entry:
        
        GRUB_SAVEDEFAULT=true
6. Save the file and exit.

7. Copy from `/boot/grub/grub.cfg` the menuentry section related to tboot 1.8.1 for `20_linux_tboot` and paste this section into the `/etc/grub.d/40_custom` file. Below is an example:

        menuentry 'Ubuntu GNU/Linux, with tboot 1.8.1 and Linux 3.16.0-30-generic' --class 
        ubuntu --class gnu-linux --class gnu --class os --class tboot {
        savedefault
        insmod part_msdos
        insmod ext2
        set root='hd0,msdos1'
        if [ x$feature_platform_search_hint = xy ]; then
        search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-efi=hd0,msdos1 
        hint-baremetal=ahci0,msdos1  8be44679-ae31-4195-9a7f-e4fc6670f1bc
             else
               search --no-floppy --fs-uuid --set=root 8be44679-ae31-4195-9a7f-e4fc6670f1bc
             fi
             echo    'Loading tboot 1.8.1 ...'
             multiboot       /boot/tboot.gz /boot/tboot.gz logging=serial,vga,memory
             echo    'Loading Linux 3.16.0-30-generic ...'
             module /boot/vmlinuz-3.16.0-30-generic /boot/vmlinuz-3.16.0-30-generic 
             root=UUID=8be44679-ae31-4195-9a7f-   e4fc6670f1bc ro   intel_iommu=on
             echo    'Loading initial ramdisk ...'
             module /boot/initrd.img-3.16.0-30-generic /boot/initrd.img-3.16.0-30-generic
             echo    'Loading sinit Xeon-5600-3500-SINIT-v1.1.bin ...'
             module /boot/Xeon-5600-3500-SINIT-v1.1.bin /boot/Xeon-5600-3500-SINIT-v1.1.bin
        }

    >**Note:** Be sure the variable `savedefault` is in the new entry otherwise add it.
8. Find the line related to the multiboot process and add this parameter at the end of the line:

		measure_nv=true
	The `measure_nv=true` value helps you enable Asset Tag functionality.
9. Update the menuentry title adding a `TCB-` prexif.

	After the changes the `/etc/grub.d/40_custom` file should look like this:

        menuentry 'TCB-Protection Ubuntu GNU/Linux, with tboot 1.8.1 and Linux 3.16.0-30-
        generic' --class ubuntu --class gnu-linux --class gnu --class os --class tboot {
             savedefault
             insmod part_msdos
             insmod ext2
             set root='hd0,msdos1'
             if [ x$feature_platform_search_hint = xy ]; then
               search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-
               efi=hd0,msdos1 --hint-baremetal=ahci0,msdos1  8be44679-ae31-4195-9a7f-e4fc6670f1bc
             else
               search --no-floppy --fs-uuid --set=root 8be44679-ae31-4195-9a7f-e4fc6670f1bc
             fi
             echo    'Loading tboot 1.8.1 ...'
             multiboot       /boot/tboot.gz /boot/tboot.gz logging=serial,vga,memory measure_nv=true
             echo    'Loading Linux 3.16.0-30-generic ...'
             module /boot/vmlinuz-3.16.0-30-generic /boot/vmlinuz-3.16.0-30-generic 
             root=UUID=8be44679-ae31-4195-9a7f-e4fc6670f1bc ro   intel_iommu=on
             echo    'Loading initial ramdisk ...'
             module /boot/initrd.img-3.16.0-30-generic /boot/initrd.img-3.16.0-30-generic
             echo    'Loading sinit Xeon-5600-3500-SINIT-v1.1.bin ...'
             module /boot/Xeon-5600-3500-SINIT-v1.1.bin /boot/Xeon-5600-3500-SINIT-v1.1.bin
        }

10. Update grub:

		# update-grub

11. Verify the new entry was added into `/boot/grub/grub.cfg`.

12. Finally restart your host and select the `TCB-` tboot entry you've specified.

		# reboot

###8.1.2 Linux (TPM 1.2) – RHEL 7
**Prerequisites Packages Installation**

1. Execute the following commands:

		# yum install tboot
		# yum install trousers

2. Install yum-utils if you are using a minimal installation of RHEL using the following command:

		# yum install yum-utils
	
3. Enable rhel-7-server-optional-rpms executing the following command:

		# yum-config-manager --enable rhel-7-server-optional-rpms

4. Install trousers-devel using the following command:

		# yum install trousers-devel

5. If you want to use kvm execute the following commands:

		# yum groupinstall "Virtualization" "Virtualization Tools" "Virtualization Client" "Virtualization Platform"
		# yum groupinstall "Debugging Tools" "System administration tools" "Java Base" "PHP Support" "Misc"
		# yum install virt-manager python-virtinst libvirt-python

6. Put the `install-patched-tpm-tools.bin` in the root directory, give it execution rights and execute it:

		# chmod +x install-patched-tpm-tools.bin
		# ./install-patched-tpm-tools.bin
    >**Note:** You can find the `tpm-patched-tools` binary in the following location: `opencit-contrib/cit-patched-tpm-tools/target`

##### Updating GRUB2 Menu

1. Execute the following command:

		# grub2-mkconfig -o /boot/grub2/grub.cfg

2. Make a backup copy of `/etc/default/grub`. In case something goes wrong, you can easily revert to the known-good copy:

	 	# cp /etc/default/grub /etc/default/grub.bak

3. Edit the file using vim or the text editor of your choice:

	 	# nano /etc/default/grub

4. Find the line that contains:

		GRUB_DEFAULT

	Change it to:

		GRUB_DEFAULT=saved

5. Add a new entry:

		GRUB_SAVEDEFAULT=true

6. Save the file and exit.

7. Copy from `/boot/grub2/grub.cfg` the menuentry section related to tboot 1.8.1 for `20_linux_tboot` and paste this section into the `/etc/grub.d/40_custom` file. Below is an example:


		menuentry 'GNU/Linux, with tboot 1.8.1 and Linux 3.16.0-30-generic' --class ubuntu --class gnu-linux --class gnu --class os --class tboot {
        savedefault
        insmod part_msdos
         insmod ext2
         set root='hd0,msdos1'
         if [ x$feature_platform_search_hint = xy ]; then
           search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-efi=hd0,msdos1 --hint-baremetal=ahci0,msdos1  8be44679-ae31-4195-9a7f-e4fc6670f1bc
         else
           search --no-floppy --fs-uuid --set=root 8be44679-ae31-4195-9a7f-e4fc6670f1bc
         fi
         echo    'Loading tboot 1.8.1 ...'
         multiboot       /boot/tboot.gz /boot/tboot.gz logging=serial,vga,memory
         echo    'Loading Linux 3.16.0-30-generic ...'
         module /boot/vmlinuz-3.16.0-30-generic /boot/vmlinuz-3.16.0-30-generic root=UUID=8be44679-ae31-4195-9a7f-   e4fc6670f1bc ro   intel_iommu=on
         echo    'Loading initial ramdisk ...'
         module /boot/initrd.img-3.16.0-30-generic /boot/initrd.img-3.16.0-30-generic
         echo    'Loading sinit Xeon-5600-3500-SINIT-v1.1.bin ...'
         module /boot/Xeon-5600-3500-SINIT-v1.1.bin /boot/Xeon-5600-3500-SINIT-v1.1.bin
		}


	>**Note:** Be sure the variable `savedefault` is in the new entry otherwise add it.

8. Find the line related to the multiboot process and add this parameter at the end of the line:

	measure_nv=true

	The `measure_nv=true` value helps you enable Asset Tag functionality.

9. Update the menuentry title adding a `TCB-` prexif.

	After the changes the `/etc/grub.d/40_custom` file should look like this:

		menuentry 'TCB-Protection GNU/Linux, with tboot 1.8.1 and Linux 3.16.0-30-generic' --class ubuntu --class gnu-linux --class gnu --class os --class tboot {
         savedefault
         insmod part_msdos
         insmod ext2
         set root='hd0,msdos1'
         if [ x$feature_platform_search_hint = xy ]; then
           search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-efi=hd0,msdos1 --hint-baremetal=ahci0,msdos1  8be44679-ae31-4195-9a7f-e4fc6670f1bc
         else
           search --no-floppy --fs-uuid --set=root 8be44679-ae31-4195-9a7f-e4fc6670f1bc
         fi
         echo    'Loading tboot 1.8.1 ...'
         multiboot       /boot/tboot.gz /boot/tboot.gz logging=serial,vga,memory measure_nv=true
         echo    'Loading Linux 3.16.0-30-generic ...'
         module /boot/vmlinuz-3.16.0-30-generic /boot/vmlinuz-3.16.0-30-generic root=UUID=8be44679-ae31-4195-9a7f-e4fc6670f1bc ro   intel_iommu=on
         echo    'Loading initial ramdisk ...'
         module /boot/initrd.img-3.16.0-30-generic /boot/initrd.img-3.16.0-30-generic
         echo    'Loading sinit Xeon-5600-3500-SINIT-v1.1.bin ...'
         module /boot/Xeon-5600-3500-SINIT-v1.1.bin /boot/Xeon-5600-3500-SINIT-v1.1.bin
		}

10. Update grub:
	
	**Legacy:**

		# grub2-mkconfig -o /boot/grub2/grub.cfg

	**UEFI:**

		# grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg

	
11. Verify the new entry was added into `/boot/grub2/grub.cfg`.

12. Finally restart your host and select the TCB boot entry you've specified.


###8.1.3 Linux (TPM 2.0) - Ubuntu 
1.	Enable TPM 2.0 Drivers in the OS.

2.	Get the tboot 1.9.4 from:

	[https://sourceforge.net/projects/tboot/files/tboot](https://sourceforge.net/projects/tboot/files/tboot)

3.	Install tboot 1.9.4 or higher with dpkg.

		# dpkg –i tboot-1.9.4-3.hd.x86_64.deb

4.	Use the `txt-stat` command to verify txt state:

		TXT measured launch: FALSE
5.	Change the grub boot loader to make Tboot the default boot option (below is an example):

		# cd /etc/grub.d/
		# ls –la
		
	Change `20_linux_tboot` to `07_linux_tboot`

		# mv 20_linux_tboot 07_linux_tboot
	
	Add this line: `GRUB_DEFAULT=0` to `/etc/default/grub`

		#  nano /etc/default/grub
		#  update-grub

6.	Install virtualization packages.

		# apt-get install kvm qemu-kvm libvirt-bin virtinst bridge-utils virt-manager

	To ensure kvm is correctly installed run:
		
		# virsh version
	You should get something like this:
	
		Compiled against library: libvirt 1.3.1
		Using library: libvirt 1.3.1
		Using API: QEMU 1.3.1
		Running hypervisor: QEMU 2.5.0

7.	Reboot. Ensure that as the system boots using the Tboot option.

8.	After the OS loads, use the `txt-stat` command to verify that the system has successfully launched in Trusted Boot mode. If successful, at the top of the output of `txt-stat` you should see:

		"TXT measured launch: TRUE"

###8.1.4 Linux (TPM 2.0) – RHEL 

1.	Enable TPM 2.0 Drivers in the OS.

2.	Get the tboot 1.9.4 from: 
[https://sourceforge.net/projects/tboot/files/tboot/](https://sourceforge.net/projects/tboot/files/tboot/)
3.	Install tboot 1.9.4 or higher with rpm.

		# rpm –i tboot-1.9.4-3.hd.x86_64.rpm
4.	Use the `txt-stat` command to verify txt state:

		TXT measured launch: FALSE
5.	Change the grub boot loader to make Tboot the default boot option (below is an example):
	
		# cd /etc/grub.d/
		# ls –la
	
	Change `20_linux_tboot` to `07_linux_tboot`

		# mv 20_linux_tboot 07_linux_tboot
	
	Add this line: `GRUB_DEFAULT=0` to `/etc/default/grub`

		#  nano /etc/default/grub
		#  update-grub
6.	Install virtualization packages.

		# yum install qemu-kvm libvirt

	Reboot the system
	To ensure kvm is correctly installed run:
	
			# virsh version
	You should get something like this:

			Compiled against library: libvirt 1.3.1
			Using library: libvirt 1.3.1
			Using API: QEMU 1.3.1
			Running hypervisor: QEMU 2.5.0

7.	Reboot. Ensure that as the system boots using the Tboot option.

8.	After the OS loads, use the `txt-stat ` command to verify that the system has successfully launched in Trusted Boot mode. If successful, at the top of the output of `txt-stat` you should see:

		TXT measured launch: TRUE

###8.1.5 Microsoft Hyper-V 2012 Server (TPM 1.2/2.0)

1.	Clear and Enable TPM. Enable Intel® TXT.

2.	Execute `dism /online /enable-feature /FeatureName:tpm-psh-cmdlets` in powershell.

3.	Execute `get-tpm` and TPMPresent and TPMReady status should be: `True`

    ![](https://01.org/sites/default/files/users/u29489/enable_tpm.png)

4.	If not, execute: `Initialize-tpm`

5.	Check the output of the `get-tpm` for `True` status.

6.	In the command line, execute the following:

    a.	bcdedit /set {bootmgr} integrityservices enable
    b.	bcdedit /set	integrityservices enable
7.	Ensure that the **bcdedit** settings are set:

		Windows Boot Manager: Integrityservices is set to enable.
		Windows Boot Loader: intergrityservices is set to enable.

    ![](https://01.org/sites/default/files/users/u29489/bcedit.jpg)
8.	Run the installer:

        mtwilson-trustagent-windows-installer-2.0-SNAPSHOT.exe
    
     ![](https://01.org/sites/default/files/users/u29489/run_the_installer.png)
 
###8.1.6 Microsoft Windows Server 2012 (TPM 1.2/2.0)
No additional steps are required to enable trusted boot for Microsoft Windows Server 2012. The TPM must be owned by the Microsoft Windows operating system; this can be redone by clearing the TPM ownership and reactivating TPM/TXT. If the TPM ownership password is known, the `tpm.msc` utility can be run.

[https://technet.microsoft.com/en-us/library/cc749022(v=ws.10).aspx](https://technet.microsoft.com/en-us/library/cc749022(v=ws.10).aspx)

This utility allows ownership to be taken (if the password is known), cleared, and so on.

##9.0 Frequently Asked Questions
**What is the process involved to upgrade the BIOS/VMM/OS of the measured host?**

When upgrading the BIOS, OS, or hypervisor versions, import new MLEs from a previously upgraded known good host as per the normal Whitelisting guidelines. As each other registered host is upgraded, either edit the host in the Attestation Server (**Host Management > Edit Host**) and re-select the MLEs used as appropriate, or delete the host (**Most Management > Delete Host**) and repeat the registration process, which automatically selects the correct MLEs if available.

**Does the Intel® CIT Attestation Server require an Internet connection?**

The Intel® CIT Attestation Server installer needs access to package repositories so that prerequisite packages can be installed. An Internet connection is not required by Intel® CIT after installation.

**Does Intel® CIT need any firewall exceptions?**

Intel® CIT requires the ports used by the web server (8443 for Tomcat) be open. If your configuration includes a remote database, the database port must be open as well (5432 for PostgreSQL, by default). The Trust Agent communicates over port 1443 by default.

**Can we have a whitelist server in a production environment?**

Intel strongly recommends configuring all whitelist servers in an isolated, non-production environment, but this is not a requirement. After the whitelist MLEs are configured, the server(s) used to generate the MLEs can be moved to production.

**Does the Intel® CIT Attestation Server database use a single-tenant model?**

Yes, the Intel® CIT database uses a single-tenant model.

**What non-Intel® CIT services are used in the Intel® Cloud Integrity Technology 2.2 release?**
* Tomcat 7.0.34
* PostgreSQL 9.3
* Monit
* Logrotate

**What are the minimum required versions for the database and web server components?**

Intel® Cloud Integrity Technology 2.2 requires Tomcat 7.0.34 as well as PostgreSQL 9.3 as minimum versions.

**How can I restart the Intel® CIT Attestation Server services if the services are not responding?**

If the Intel® CIT Attestation Server is not responding, restart the JVM processes using the following command:

	$ mtwilson restart

**Does the Attestation Server feature high availability?**

Yes, the Attestation Server supports high availability. If the application server hangs or otherwise fails, it automatically restarts without additional manual input by the monit process monitoring service. This functionality requires the **monit** option in the `.env` file during installation. Additional functionality is provided by VMware High Availability. The Attestation Server can also be configured in an Active/ Passive or Active/Active mode using a shared database. For additional options, refer to [Section 5.11](#511-high-availability-guidelines), **“High Availability Guidelines”** and the documentation for your specific hypervisor.

**What are the password requirements for Intel® CIT?**

Intel® CIT does not have any internal requirements for password length or complexity. However, the database servers (MySQL and PostgreSQL) do have special character restrictions. The following characters cannot be used in a database password:

/ \ | '

If using PostgreSQL for the Intel® CIT database, the following additional characters cannot be used:

& * ()

**Can the database password be changed?**

The database passwords can be changed at any time. A command-line script is included with tIntel® CIT to automate this process, and automatically changes the database password and update the relevant Intel® CIT configuration files.

	$ mtwilson change-db-pass

The script prompts for a new password, and automatically updates the database password in the existing configuration files and the database itself. If the properties files have been encrypted (refer to [Section 5.10](#510-security-configuration) for details on encrypting the properties files), the `$MTWILSON_PASSWORD` environment variable needs to be set with the encryption password before running the `change-db-pass` command.

The database password can also be changed manually. Users need to change the password for the database user directly in MySQL or Postgres, update each of the `db.password` parameters in the
`.properties` files in `/etc/intel/cloudsecurity`, and restart the Intel® CIT services. The manual commands for changing passwords in MySQL and PostgreSQL are:

For MySQL:

	$ dpkg-reconfigure mysql-server-5.1 # enter desired password

For Postgres:

	$ psql PostgreSQL
	> alter user username with password 'new_password';
	> \q

**Is TPM portable?**

Yes, TPM is currently portable. Current behavior:

* In ESXi:
    * TPM portability is possible only if the TPM is manually cleared in the BIOS console. Otherwise, the TXT launch is not successful at boot. 
    * PCR 0 remains the same after TPM replacement. This is due to TPM clear and re-provision.
* In Open Source Linux:
    * TPM portability is possible across two servers.
    * PCR 0 changes after TPM replacement. PCR 0 is extended with previous hash value so a new set of PCR 0 is derived.
* TPM Clear > TPM off > TPM On operation is required from the BIOS console to recover the actual PCR 0 value.
 

##Legal

No license (express or implied, by estoppel or otherwise) to any intellectual property rights is granted by this document.

Intel disclaims all express and implied warranties, including without limitation, the implied warranties of merchantability, fitness for a particular purpose, and non-infringement, as well as any warranty arising from course of performance, course of dealing, or usage in trade.

This document contains information on products, services and/or processes in development. All information provided here is subject to change without notice. Contact your Intel representative to obtain the latest forecast, schedule, specifications and roadmaps.

The products and services described may contain defects or errors which may cause deviations from published specifications.

Copies of documents which have an order number and are referenced in this document may be obtained by calling 1-800-548-4725 or by visiting [www.intel.com/design/literature.htm](www.intel.com/design/literature.htm) .

Intel and the Intel logo are trademarks of Intel Corporation in the U.S. and/or other countries.

*Other names and brands may be claimed as the property of others.

© 2016 Intel Corporation.






                                           

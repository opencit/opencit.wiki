# Contents

* [Quick Start](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#quick-start)
* [Dependencies](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#dependencies)
* [Commands](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#commands)
* [Help](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-AgenTable 1 Default installation paths for Trust Agentt#help)
* [Start](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#start)
* [Stop](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#stop)
* [Restart](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#restart)
* [Status](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#status)
* [Version](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#version)
* [Authorize](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#authorize)
* [Setup](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#setup)
* [Uninstall](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#uninstall)
* [Installation and Setup](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#installation-and-setup)
* [Installation](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#installation)
* [Running Trust Agent](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#running-trust-agent)
* [Setup](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#setup-1)
* [Configuration](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#configuration)
* [Running with a non-root user](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#running-with-a-non-root-user)
* [Access Control](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#access-control)
* [Users and Permissions](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#users-and-permissions)
* [Integrating with Mt Wilson 2.0](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#integrating-with-mt-wilson-20)
* [Restricting Access by IP Address or Hostname](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#restricting-access-by-ip-address-or-hostname)
* [Automation](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#automation)
* [Troubleshooting](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#troubleshooting)
* [Trust Agent Web Service API](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#trust-agent-web-service-api)
* [Get version](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Trust-Agent#get-version)

## **Quick Start**

To install the trust agent, follow these steps:

1. Copy the trust agent installer `opencit/installers/TrustAgentLinuxInstaller/target/mtwilson-trustagent-installer-2.0.7.bin` to the target host
2. Create a file trustagent.env containing your preferred settings and place it in your home directory (for example /root/trustagent.env). The available settings are described in the Configuration section of this document. You can automatically generate a minimum trustagent.env file from Mt Wilson by browsing to `/mtwilson/v2/util/trustagent-env-file.html` on your Mt Wilson server and entering your admin username and password. Example content of trustagent.env:

    MTWILSON_API_URL=https://10.1.71.56:8443/mtwilson/v2

    MTWILSON_API_USERNAME=admin

    MTWILSON_API_PASSWORD=94i3kPN7bObnJ5Qo

    MTWILSON_TLS_CERT_SHA1=eeb9d481bd779b9a6dfcf65a5ee9b2f889906e02

3. Run the trust agent installer
4. You can stop and restart the trust agent using the following commands:

    tagent stop

    tagent start

5. To see a summary of available commands:

    tagent help

##**Dependencies**
In addition to the source projects, the trust agent depends on the following artifacts which may not be included with the installer:

* TPMModule
* trousers
* [tpm-tools patched](https://github.com/opencit/opencit-contrib)
* tpm-quote-tools
* openssl

##**Commands**

###**Help**
**tagent help**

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
    download-mtwilson-tls-certificate
    download-mtwilson-privacy-ca-certificate
    request-endorsement-certificate
    request-aik-certificate
    register-tpm-password

###**Start**

**tagent start**


    Started trust agent

###**Stop**

**tagent stop**


    Stopped trust agent

###**Restart**

**tagent restart**

    Stopped trust agent
    Started trust agent

###**Status**

**tagent status**


    Trust agent is running

Or, if the service is not running, you would see this instead:

    Trust agent is not running

###**Version**

**tagent version**

    trustagent
    Version 2.0-SNAPSHOT
    Build release-2.0 at 2014-07-16T15:37:28.702-0700

###**Authorize**

**tagent authorize**

    Stopped trust agent
    Started trust agent

###**Setup**

This command is fully described in the “Installation and Setup” section of the manual.

    tagent setup

###**Uninstall**
**tagent setup**

    Stopped trust agent
    Stopping Monit service...


##**Installation and Setup**

Trust Agent installation is the process of copying the Trust Agent application files to a target host operating system. After successful installation, the Trust Agent application is ready for setup on the target host but is not ready to answer remote attestation requests.

Trust Agent setup is the process of configuring the Trust Agent and authorizing the local TPM with the Mt Wilson Endorsement CA. After successful setup, the Trust Agent application is ready to answer remote attestation requests and can be registered with Mt Wilson.

###**Installation**

The Trust Agent 2.0 application default installation paths are:

Table 1 Default installation paths for Trust Agent

 ![Table 1 Default installation paths for Trust Agent](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table1.png)


**Installation steps (automated by installer)**

1. Create a trustagent system user account with no shell
2. Create /opt/trustagent and subdirectories bin, configuration, java, log, var (or link any of these to other destinations such as /etc/trustagent, /var/trustagent, /var/log/trustagent); change ownership of log and data directories to trustagent system user; configuration and binaries directories will be owned by root user
3. Copy binaries to /opt/trustagent/bin; change ownership of binary files to root but readable by trustagent system user
4. Copy Java files to /opt/trustagent/java; change ownership of java files to root but readable by trustagent system user

###**Running Trust Agent**

If the configuration file is encrypted, you must provide the encryption password in an environment variable before running the Trust Agent:


    export TRUSTAGENT_PASSWORD=password

**Execute all setup tasks**

The setup tasks are documented in the next section. The following command will execute all setup tasks, in order:


    tagent setup

Any environment variables needed by the setup tasks should be set before running the command. When all the setup tasks complete successfully there will not be any output on the screen. Errors and warnings will be shown on the screen. More detailed information is written to the trust agent log.

###**Setup**

The setup tasks complete the following steps:



1. ` “tagent setup configure-from-environment”` Copy environment variables defined in trustagent.env to trustagent.properties, automatically converting names; for example MTWILSON_TLS_CERT_SHA1 becomes mtwilson.tls.cert.sha1
2. ` “tagent setup create-keystore-password”` Create Trust Agent keystore password; randomly generated and stored in trustagent.properties
3. `“tagent setup create-tls-keypair”` Create Trust Agent SSL key pair; default distinguished name CN=trustagent and can be customized by setting TRUSTAGENT_TLS_CERT_DN (trustagent.tls.cert.dn), TRUSTAGENT_TLS_CERT_IP (trustagent.tls.cert.ip), and TRUSTAGENT_TLS_CERT_DNS (trustagent.tls.cert.dns)
4. `“tagent setup create-admin-user”` Create a Trust Agent Administrator account; if the variables TRUSTAGENT_ADMIN_USERNAME and TRUSTAGENT_ADMIN_PASSWORD are set those values will be used; otherwise in an interactive install the administrator will be prompted for the information; otherwise the default username will be “admin” and the password will be stored in /opt/trustagent/configuration/private/admin.txt for the administrator to read and then delete; the administrator account can be reset at any time via the command line “tagent password admin [permissions]”; the trust agent stores its authorized users credentials in a salted and hashed password file /opt/trustagent/configuration/users.txt and permissions file /opt/trustagent/configuration/permissions.txt
5. ` “tagent setup create-tpm-owner-secret create-tpm-srk-secret create-aik-secret”` Generate TPM ownership secret, SRK secret, and AIK secret if they have not yet been generated
6. ` “tagent setup take-ownership”` Take ownership of the TPM and generate a random owner secret
7. `“tagent setup download-mtwilson-tls-certificate”` Connect to Mt Wilson to download its SSL certificate; uses MTWILSON_API_URL (copied to trustagent.properties as mtwilson.api.url) if the variable MTWILSON_TLS_CERT_SHA1 is set then its content (in hex) will be used to validate the Mt Wilson SSL certificate to prevent MITM attacks; if the MTWILSON_TLS_CERT_SHA1 is not set the administrator will be prompted to verify the SSL certificate fingerprint in an interactive install; otherwise a non-interactive install would fail.
8. `“tagent setup download-mtwilson-privacy-ca-certificate”` Connect to Mt Wilson to download its Privacy CA Certificate; uses MTWILSON_API_URL, MTWILSON_API_USERNAME, and MTWILSON_API_PASSWORD
9. `“tagent setup request-endorsement-certificate”` Request an Endorsement Certificate (EC) from Mt Wilson Privacy CA; uses MTWILSON_API_URL, MTWILSON_API_USERNAME and MTWILSON_API_PASSWORD during install (these are copied to trustagent.properties mtwilson.api.username and mtwilson.api.password)
10. `“tagent setup request-aik-certificate”` Request an Attestation Identity Key Certificate (AIK Certificate) from Mt Wilson Privacy CA
11. ` “tagent setup register-tpm-password”` (optional) Register the TPM owner secret with Mt Wilson in order to use it when pull-provisioning asset tags, which decreases the number of reboots required; this is not necessary when using push-provisioning


###**Configuration**

The following settings may be declared in trustagent.env before setup or edited in trustagent.properties after setup, with the exception of TRUSTAGENT_PASSWORD which is only available as an environment variable.

**Table 2 Available Trust Agent Settings**

![Table 2 Available Trust Agent Settings](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table2.1.png)

![Table 2 Available Trust Agent Settings](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table2.2.png)

The following settings can be added to the Java command line when starting the trust agent in order to influence other aspects of its behavior such as filesystem locations. Most are available as environment variables, except for fs.name and fs.root. To pass these settings to the trust agent, add them as JVM arguments. For example: java -Dfs.root=/usr/local -cp $CLASSPATH com.intel.dcsg.cpg.console.Main start-http-server


**Table 3 Filesystem Layout Settings** 

![Table 3 Filesystem Layout Settings](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table3.1.png)

![Table 3 Filesystem Layout Settings](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table3.2.png)

The following files are located in the trust agent configuration folder (by default /opt/trustagent/configuration) - their names and locations are not configurable other than changing the location of the configuration folder itself.

**Table 4 Configuration files in /opt/trustagent/configuration**

![Table 4 Configuration files in/opt/trustagent/configuration](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table4.png)


##**Running with a non-root user**

This section outlines the steps required to install and configure Trust Agent to run as a non-root user “tagent” whose home directory is “/home/tagent” is the only place the non-root user has write access on the system.

Lines with light grey text indicate expected output.

    cp trustagent-2.0-SNAPSHOT.zip /home/tagent
    unzip trustagent-2.0-SNAPSHOT.zip
    ls /home/tagent
    bin configuration env.d hypertext java
    chmod +x bin/*
    PATH=$PATH:/home/tagent/bin
    mkdir -p var/run
    mkdir var/backup
    vi configuration/logback.xml
    <file>/var/log/trustagent/trustagent.log</file>
    <file>/home/tagent/var/log/trustagent/trustagent.log</file>
    vi env.d/trustagent
    TRUSTAGENT_HOME=/opt/trustagent
    TRUSTAGENT_CONF=/opt/trustagent/configuration
    TRUSTAGENT_JAVA=/opt/trustagent/java
    TRUSTAGENT_LOGFILE=/var/log/trustagent/trustagent.log
    TRUSTAGENT_PIDFILE=/var/run/trustagent.pid
    TRUSTAGENT_HOME=/home/tagent
    TRUSTAGENT_CONF=/home/tagent/configuration
    TRUSTAGENT_JAVA=/home/tagent/java
    TRUSTAGENT_LOGFILE=/home/tagent/var/log/trustagent/trustagent.log
    TRUSTAGENT_PIDFILE=/home/tagent/var/run/trustagent.pid
    vi bin/tagent
    DAEMON=/opt/trustagent/$NAME
    TRUSTAGENT_HOME=${TRUSTAGENT_HOME:-/opt/trustagent}
    TRUSTAGENT_CONF=${TRUSTAGENT_CONF:-/opt/trustagent/configuration}
    TRUSTAGENT_JAVA=${TRUSTAGENT_JAVA:-/opt/trustagent/java}
    TRUSTAGENT_BIN=${TRUSTAGENT_BIN:-/opt/trustagent/bin}
    TRUSTAGENT_ENV=${TRUSTAGENT_ENV:-/opt/trustagent/env.d}
    TRUSTAGENT_VAR=${TRUSTAGENT_VAR:-/opt/trustagent/var}
    TRUSTAGENT_PID_FILE=/var/run/trustagent.pid
    TRUSTAGENT_HTTP_LOG_FILE=/var/log/trustagent/http.log
    trustagent_uninstall() {
    datestr=`date +%Y-%m-%d.%H%M`
    mkdir -p /var/backup/trustagent.configuration.$datestr
    cp -r /opt/trustagent/configuration/* /var/backup/trustagent.configuration.$datestr
    rm /usr/local/bin/tagent
    rm -rf /opt/trustagent
    }
    DAEMON=/home/tagent/bin/tagent.sh
    TRUSTAGENT_HOME=${TRUSTAGENT_HOME:-/home/tagent}
    TRUSTAGENT_CONF=${TRUSTAGENT_CONF:-/home/tagent/configuration}
    TRUSTAGENT_JAVA=${TRUSTAGENT_JAVA:-/home/tagent/java}
    TRUSTAGENT_BIN=${TRUSTAGENT_BIN:-/home/tagent/bin}
    TRUSTAGENT_ENV=${TRUSTAGENT_ENV:-/home/tagent/env.d}
    TRUSTAGENT_VAR=${TRUSTAGENT_VAR:-/home/tagent/var}
    TRUSTAGENT_PID_FILE=/home/tagent/var/run/trustagent.pid
    TRUSTAGENT_HTTP_LOG_FILE=/home/tagent/var/log/trustagent/http.log
    trustagent_uninstall() {
    datestr=`date +%Y-%m-%d.%H%M`
    mkdir -p /home/tagent/var/backup/trustagent.configuration.$datestr
    cp -r /home/tagent/configuration/* /home/tagent/var/backup/trustagent.configuration.$datestr
    14 Trust Agent Administration| Intel Corporation
    rm -f /home/tagent/configuration/trustagent.properties /home/tagent/configuration/trustagent.jks /home/tagent/configuration/users.txt /home/tagent/configuration/permissions.txt
    }

##**Access Control**

You can control who may access the trust agent by creating users and assigning permissions. You can also require that clients connect only from specific IP addresses or hostnames.

###**Users and Permissions**

You can use the “tagent password” command to set and reset user passwords and permissions. The following examples create five different users named user1 through user5, each with a different password or permission set. If permissions are specified they must be in one argument. The special permission *:* means all access.

    tagent password user1 password1
    tagent password user2 password2 *:*
    tagent password user3 password3 tpm:endorse,tpm:quote,host:info,aik:create
    tagent password user4 --nopass
    tagent password user5 --nopass *:*

You can provide the password in an environment variable:

    export PASSWORD=password6
    tagent password user6 env:PASSWORD *:*

If you don’t specify a password in the command line or as an environment variable, you will be prompted:

    tagent password user7
    Choose a password for user7
    Password:
    Password (again):

At this time it’s not possible to be prompted for a password and specify permissions at the same time. To add a user with permissions and be prompted for the password, perform two steps:

    tagent password user8 --nopass *:*
    tagent password user8
    Choose a password for user8
    Password:
    Password (again):

To remove access for a user, use the --remove option:


    tagent password user9 --remove

If you attempt to remove a user that does not exist you will still see the success message “Removed username user9”.


##**Integrating with Mt Wilson 2.0**

Mt Wilson 2.0 does not support accessing the trust agent with a username and password. Authentication cannot be disabled on the trust agent. However, you can set an empty password in order to achieve the same effect. The client must still send the authorization header. Mt Wilson 2.0 sends an authorization header for username “mtwilson” with an empty password when accessing the trust agent. For example, the following command sets an empty password for the “mtwilson” user who has permissions to use all the trust agent web services:

    tagent password mtwilson --nopass *:*
    
The following authorization header is sent by Mt Wilson to access the trust agent as the “mtwilson” user with no password:


    Authorization: Basic bXR3aWxzb246

##**Restricting Access by IP Address or Hostname**

To restrict access to a set of addresses or hostnames, edit /opt/trustagent/configuration/shiro.ini and ensure the following lines are presen[https://mtwilson.server.com/mtwilson/v2/util/trustagent-env-file.html](https://mtwilson.server.com/mtwilson/v2/util/trustagent-env-file.html)t:

    [main]
    hostFilter=com.intel.mtwilson.shiro.authz.HostFilter
    hostFilter.allow=127.0.0.1,192.168.1.100,netops.datacenter.com
    [urls]
    /index.html = anon
    /** = hostFilter

The “hostFilter.allow” line can have a comma-separated list of ip addresses and hostnames. At this time it does not support CIDR addressing or wildcards in hostnames but this may be added in a future release.


##**Automation**

Mt Wilson can generate a minimum trustagent.env file for you automatically.

Browse to [https://mtwilson.server.com/mtwilson/v2/util/trustagent-env-file.html](https://mtwilson.server.com/mtwilson/v2/util/trustagent-env-file.html) and enter the username and password you want to use for provisioning the trust agent. When you click submit the server will generate a file that looks like this:

    MTWILSON_API_URL=https://10.1.71.56:8443/mtwilson/v2
    MTWILSON_API_USERNAME=admin
    MTWILSON_API_PASSWORD=94i3kPN7bObnJ5Qo
    MTWILSON_TLS_CERT_SHA1=eeb9d481bd779b9a6dfcf65a5ee9b2f889906e02

With the username and password you provided, the server URL, and the server’s TLS certificate fingerprint already included.

You can save that file as trustagent.env and edit it further to add any other settings you need.

When you need to re-authorize the TPM after clearing ownership, or re-authorize the TPM after a new Mt Wilson installation, you can run the “tagent authorize” command which is a shortcut for “tagent setup --force download-mtwilson-tls-certificate download-mtwilson-privacy-ca-certificate request-endorsement-certificate request-aik-certificate” and also prompts for required environment variables.


##**Troubleshooting**

**Environment variables**

Note that the content of trustagent.env is only read when you run the installer. When running “tagent setup” by itself the same variables are used only if they are already in the environment - they are not read from trustagent.env again.

**Error logs**

Usually there will be error messages in the log file that are useful for troubleshooting.

**/var/log/trustagent/install.log**

The installation log is located at and contains messages from the installer.

**/var/log/trustagent/trustagent.log**

The trust agent log contains messages from the tagent command and the running trust agent. Note that even during installation some messages will be written here if they were generated by any of the “tagent setup” commands.


####**Validating the current configuration**

**Check that Mt Wilson has initialized its Privacy CA and Endorsement CA:**

    mtwilson setup SetupManager create-privacy-ca --no-exec
    mtwilson setup SetupManager create-endorsement-ca --no-exec

####**SSL Errors**

**No subject alternative names matching IP address**

Example line from error log:

    javax.ws.rs.ProcessingException: javax.net.ssl.SSLHandshakeException: java.security.cert.CertificateException: No subject alternative names matching IP address 192.168.1.100 found

Solution on trusted host is to recreate the SSL certificate and specify the IP address in the subject alternative name. Set the TRUSTAGENT_TLS_CERT_IP variable to a comma-separated list of one or more IP addresses to add to the SSL certificate and recreate the certificate, then restart the trust agent for the new certificate to be used.

    export TRUSTAGENT_TLS_CERT_IP=127.0.0.1,192.168.1.100
    tagent setup create-tls-keypair --force
    tagent stop && tagent start

No name matching server-name found

Example line from error log:

    Error: Error provisioning TPM: javax.net.ssl.SSLHandshakeException: java.security.cert.CertificateException: No name matching mtw-2-beta found
    Error: Setup task error: javax.ws.rs.ProcessingException: javax.net.ssl.SSLHandshakeException: java.security.cert.CertificateException: No name matching mtw-2-beta found

This means the MTWILSON_API_URL was configured with a hostname (in this example “mtw-2-beta”) but that Mt Wilson server’s SSL certificate does not include its hostname. It was probably created using IP address only.


    java.lang.NoClassDefFoundError: org/bouncycastle/jce/spec/ECPublicKeySpec

This problem has not yet been resolved.

Tspi_NV_DefineSpace failed: 0x00000803 - layer=tpm, code=0803 (2051), TPM is defending against dictionary attacks and is in some time-out period

The TPM’s dictionary attack defense has been triggered and in order to continue it must be reset. Besides a real attack on the TPM, this condition may happen if you attempt to run the installer multiple times on a server where the TPM is already owned and you have not correctly set the TPM_OWNER_SECRET variable before running the installer.

Use the following command to reset the dictionary attack lock:


    tpm_resetdalock -x

The -x option is only available in the patched tpm-tools-1.3.8 and indicates that the owner password is hex-encoded. The command will prompt for the password; paste in the hex-encoded tpm.owner.secret from trustagent.properties.

The trust agent intentionally does not attempt to clear the dictionary attack lock itself.

##**Trust Agent Web Service API**

The following APIs assume a trust agent base URL like [https://hostname:1443/v2](https://hostname:1443/v2) where hostname is either the hostname or IP address of the host on which the Trust Agent is installed.

The Trust Agent supports content negotiation but is limited to a few supported content types as documented below for each API. This means clients can either send an Accept header or use a filename extension that indicates the same acceptable content type.

For example, a client can send a request like GET [https://hostname:1443/v2/host](https://hostname:1443/v2/host) with an Accept: application/json header or instead send a request like GET [https://hostname:1443/v2/host.json](https://hostname:1443/v2/host.json) without any Accept header in order to receive JSON output.

The examples below omit the required HTTP Authorization header on the request. Use the “tagent password” command to create, edit, and remove usernames and permissions on the trust agent host, and add the appropriate Authorization header for HTTP BASIC authentication when making requests.

**Table 5 Content Types and Filename Extensions**

![Table 5 Content Types and filename Extensions](https://01.org/sites/default/files/users/u26957/ocit_207_ta_table5.png)
 
###**Get version**

The version API does not require authentication.

Example request:

    GET /version.xml or GET /version.json
    Example XML response:
    <version>
    <timestamp>2014-07-16T15:37:28.702-0700</timestamp>
    <version>2.0-SNAPSHOT</version>
    <branch>dev-2.1-sprint-5</branch>
    </version>
    19 Trust Agent Administration| Intel Corporation

**Get host information**

Example request:


    GET /host.xml or GET /host.json

Example XML response:

    <host_info>
    <timestamp>1396853770479</timestamp>
    <error_code>OK</error_code>
    <error_message>OK</error_message>
    <os_name>Ubuntu</os_name>
    <os_version>12.04</os_version>
    <bios_oem>Intel Corp.</bios_oem>
    <bios_version>S5500.86B.01.10.0049.042120101343</bios_version>
    <vmm_name>QEMU</vmm_name>
    <vmm_version>1.0.0</vmm_version>
    <processor_info>C1 06 02 00 FF FB EB BF</processor_info>
    <hardware_uuid>C82077C1-2349-11DF-BCB4-001517DAFAFC</hardware_uuid>
    </host_info>

**Get AIK**

Example request:

    GET /aik.pem or GET /aik.crt

Example PEM response:

    -----BEGIN CERTIFICATE-----
    MIICuzCCAaOgAwIBAgIGAUU9UFFmMA0GCSqGSIb3DQEBBQUAMBkxFzAVBgNVBAMMDkhJU19Qcml2
    YWN5X0NBMB4XDTE0MDQwNzE3NTA0NVoXDTI0MDQwNjE3NTA0NVowADCCASIwDQYJKoZIhvcNAQEB
    BQADggEPADCCAQoCggEBANN3nC4v3/lQsPOEQ45k+n0MvnTXRmpLON4Ake9c0qaGz0e3mBBL3+/E
    koCgvSX2zvsomsK/B3QKcf0HFl1GU3xReQL8nqvSiF5/D4Y32erbLguMcA0MpvGMgb57yToUBX1X
    H7JNxg3n+AAvgdOuRnkk/ntieOmp76CQGd68EMU5EnOyxiCnHDqOc51TuQBzP+K1e6MLgcvewAP8
    VJOrTWj3WRP/zQGS1/Mwc3Cpd7qV6pMWUo3NXxLc2TDltDpnD1Yrn1ex7r94JIrUnFtiEJ3tJGIs
    mXE1EsTp5GVEL6qAgGCAN7Wxc57CrOFcCk4LDGfC2tIFixbx7GO/YFoE9fcCAwEAAaMiMCAwHgYD
    VR0RAQH/BBQwEoEQSElTIElkZW50aXR5IEtleTANBgkqhkiG9w0BAQUFAAOCAQEAbC3c/8EZ8iBD
    8nBWDZLI/U0n8+zKrKrBPegM0p/pxkxnbm/IQyIUg4/mK0KgMPWwe6IufSdwFxiWlkIx2u0bg9d6
    w/jUsONDR4idmmbCeCFerSd89KnBZzPM9txpm1mvcClvBwXK1a/e7ElLBBQWG4so7lh4jyuEwT1A
    RaP54dmLEs6GSR8NXZ9rZrGWMrYgjrLhSjoWbmqSOcWyG1/xRRMLn5qMZaOG5rA0K+dKz1XcXUJw
    MeMZbGB9gIXcHUX+GtsyTRPerd/81VmIWM3XHPh4SJfPoi8nYddWCIEVzS5DzujpzvSRfgGB8hbp
    nLH3YgnKwWYLbQq46M60TB1P4Q==
    -----END CERTIFICATE-----
    

**Get Privacy CA**

Example request:

    GET /aik/ca.pem or GET /aik/ca.crt

Example PEM response:

    -----BEGIN CERTIFICATE-----
    MIIDLDCCAhSgAwIBAgIGAUTsJWFDMA0GCSqGSIb3DQEBBQUAMBkxFzAVBgNVBAMMDkhJU19Qcml2
    YWN5X0NBMB4XDTE0MDMyMjIzMzQzNloXDTI0MDMyMTIzMzQzNlowGTEXMBUGA1UEAwwOSElTX1By
    aXZhY3lfQ0EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCCnbxui3paJe1uYnZRAy9F
    B2SmBy827btugYRaCE9jPJJFcjjhdTuY+byOmgEiDH4Jildk4IR07m7wbKSZ0Adc/9EokdtcDIaX
    MYiWKacblhq+ve+2u7L5Eokv2O5+e/cMGpaSU9uH51f9Dr7PY2Oti0csPrz15lGTnaXEu6cC9rjL
    IhAifpzmWQe5LFrykmM991qlY/ZNUnNL7dlU5Yx5fljstJhhZKHq1rxgmakc4uzWojKZnnHa6tJj
    zP1LNVJGevK/nUMJtw1IwttnWGAjxheuKqkmgeIRRd7C1yZNDwm4wFmlSl+0cC7AdDFmNVqasQfV
    8TzlvgauLLehbVT/AgMBAAGjejB4MB0GA1UdDgQWBBQ81LgGO82HXvDMMxpyCkyIimSkEDAPBgNV
    HRMBAf8EBTADAQH/MEYGA1UdIwQ/MD2AFDzUuAY7zYde8MwzGnIKTIiKZKQQoR2kGzAZMRcwFQYD
    VQQDDA5ISVNfUHJpdmFjeV9DQYIGAUTsJWFDMA0GCSqGSIb3DQEBBQUAA4IBAQAQYpC+72gu1XY/
    sXpl6T2WJwEjI5pXiol3oAw3JNuWXTwECTddc6snWpK2vwzlEhn2nMsFlFzjDdkY2DVw29nWLe1+
    HWmeg9YyQ/CYfDkNTmnKWkNaj+OY2f0enRdV0BSL6Yr6hxJgjTzLDAU17FfSG8nMnZ9gb9hBFPcd
    op34VeNwgsBYprGhTo+2gTbosADXDc40sOf7iPoVqGz97Es5RFZLJQofdX4A1wSzUKiAXqNOUpZF
    RFPANCrhaUkkqmvsY6qug7vr+eEOD1afX3ILJmLxfBGeyLD86ldnMFnJynU7huvbZd8S3kMkU+2x
    ksJidF5etxhmie73S2eAboWj
    -----END CERTIFICATE-----

**Get TPM quote**

Example request:

    POST /tpm/quote.xml or POST /tpm/quote.json

The request body content type may be JSON or XML. The JSON request looks like this:

    {"nonce":"1aQNqvIIgf1kY2cO5DZ68FYE7H0=","pcrs":[0,17,18,19]}

The nonce value is 20 bytes base64-encoded. The client chooses the nonce. The trust agent will automatically extend its IP address to the nonce before using it in the quote. The extend operation is nonce1 = sha1( nonce0 || ip-address ) where nonce0 is the original input nonce (20 bytes) and nonce1 is the extended nonce used in the TPM quote (20 bytes), and the ip-address is the 4-byte encoding of the IP address.

Note that currently the modules are returned as base64-encoded XML in both XML and JSON output formats.

The XML response looks like this:
    
    <tpm_quote_response>
    <timestamp>1396871823858</timestamp>
    <client_ip>192.168.122.1</client_ip>
    <error_code>0</error_code>
    <error_message>OK</error_message>
    <quote>AAMBAA4AAABQhrEJN0kDQ5xzRQpHn9mNlKLwyYOpDjIz4zVdP4nGtOsNcgnTge8BT6RUcyMEMAsU
    0c2c1w5kUPFvOA/ay4TLE8VLe+ghBW5aKeleeCo9p+hKBSc4SPPipnPdQ9Tjr+FlzeBJx2ML8Auy
    BptRLqDS3d2iuQn18PJ0nLChbqBrkbbj4+9vCEBk9Ybi6CNpgWcw+p5RgGMa0auB0Oxq4JvDaVAj
    vvsgh6Kx5dyXtYRTCsS8Z5RRSJK8wv7d//wjzuFYqw/BNvksNU0pZ8wFuwsNdRV6EARTs5xIVjek
    a1+kfuCyWYgm1LNwTW5iLNCjxg3zjdK5TnM4+QS454o6flH85picZSoJyYT1WLYmQEg9VK/7LF5/
    YUInPLd89GLNKdYXGQdvkiPDQGZlAG8h087ycjY9NyPrcXtBm15nm/R7bxEic1E6fl9xw7MIw40w
    DM21</quote>
    <event_log>PG1lYXN1cmVMb2c+PHR4dD48dHh0U3RhdHVzPjE8L3R4dFN0YXR1cz48b3NTaW5pdERhdGFDYXBhYmlsaXRpZXM+MDAwMDAwMDA8L29zU2luaXREYXRhQ2FwYWJpbGl0aWVzPjxzaW5pdE1sZURhdGE+PHZlcnNpb24+ODwvdmVyc2lvbj48c2luaXRIYXNoPmZlZTM2NTAyMzdlMjE2ZGEyMTU5ZDZmNGVmODVkMzNiM2I4ZDNiYmU8L3Npbml0SGFzaD48bWxlSGFzaD44NzgwNjNjYTQ5ODE2NjU1YTZjMWViNjhmODI3ZTI5MzQzZTc1NmQzPC9tbGVIYXNoPjxiaW9zQWNtSWQ+MDBjNDAwMDAwMDFhMDAwMDAwMDAwMDAwZmZmZmZmZmZmZmZmZmZmZjwvYmlvc0FjbUlkPjxtc2VnVmFsaWQ+MDwvbXNlZ1ZhbGlkPjxzdG1IYXNoPjAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDA8L3N0bUhhc2g+PHBvbGljeUNvbnRyb2w+MDAwMDAwMDI8L3BvbGljeUNvbnRyb2w+PGxjcFBvbGljeUhhc2g+MDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDwvbGNwUG9saWN5SGFzaD48cHJvY2Vzc29yU0NSVE1TdGF0dXM+MDAwMDAwMDE8L3Byb2Nlc3NvclNDUlRNU3RhdHVzPjxlZHhTZW50ZXJGbGFncz4wMDAwMDAwMDwvZWR4U2VudGVyRmxhZ3M+PC9zaW5pdE1sZURhdGE+PG1vZHVsZXM+PG1vZHVsZT48cGNyTnVtYmVyPjE3PC9wY3JOdW1iZXI+PG5hbWU+dGJfcG9saWN5PC9uYW1lPjx2YWx1ZT45NzA0MzUzNjMwNjc0YmZlMjFiODZiNjRhN2IwZjk5YzI5N2NmOTAyPC92YWx1ZT48L21vZHVsZT48bW9kdWxlPjxwY3JOdW1iZXI+MTg8L3Bjck51bWJlcj48bmFtZT54ZW4uZ3o8L25hbWU+PHZhbHVlPjMyNTAwMmVmYjMzNjFhMDZmYTNlODA4YTQ5ZjQ2ODJlNDJiY2ZmYmQ8L3ZhbHVlPjwvbW9kdWxlPjxtb2R1bGU+PHBjck51bWJlcj4xOTwvcGNyTnVtYmVyPjxuYW1lPnZtbGludXo8L25hbWU+PHZhbHVlPmZjMmI5YjcyN2RiNGQ1ZmMyMGQzYjJhZTgyZDFjNjZmMjIwNmViMmE8L3ZhbHVlPjwvbW9kdWxlPjxtb2R1bGU+PHBjck51bWJlcj4xOTwvcGNyTnVtYmVyPjxuYW1lPmluaXRyZDwvbmFtZT48dmFsdWU+Y2U5MGMxMTc1Yzc0OGJkYzJhNjUwM2ZjNDY5M2ExOTI5MjNiZDQ2ODwvdmFsdWU+PC9tb2R1bGU+PC9tb2R1bGVzPjwvdHh0PjwvbWVhc3VyZUxvZz4K</event_log>
    <aik>MIICuzCCAaOgAwIBAgIGAUU9UFFmMA0GCSqGSIb3DQEBBQUAMBkxFzAVBgNVBAMMDkhJU19Qcml2
    YWN5X0NBMB4XDTE0MDQwNzE3NTA0NVoXDTI0MDQwNjE3NTA0NVowADCCASIwDQYJKoZIhvcNAQEB
    BQADggEPADCCAQoCggEBANN3nC4v3/lQsPOEQ45k+n0MvnTXRmpLON4Ake9c0qaGz0e3mBBL3+/E
    koCgvSX2zvsomsK/B3QKcf0HFl1GU3xReQL8nqvSiF5/D4Y32erbLguMcA0MpvGMgb57yToUBX1X
    H7JNxg3n+AAvgdOuRnkk/ntieOmp76CQGd68EMU5EnOyxiCnHDqOc51TuQBzP+K1e6MLgcvewAP8
    VJOrTWj3WRP/zQGS1/Mwc3Cpd7qV6pMWUo3NXxLc2TDltDpnD1Yrn1ex7r94JIrUnFtiEJ3tJGIs
    mXE1EsTp5GVEL6qAgGCAN7Wxc57CrOFcCk4LDGfC2tIFixbx7GO/YFoE9fcCAwEAAaMiMCAwHgYD
    VR0RAQH/BBQwEoEQSElTIElkZW50aXR5IEtleTANBgkqhkiG9w0BAQUFAAOCAQEAbC3c/8EZ8iBD
    8nBWDZLI/U0n8+zKrKrBPegM0p/pxkxnbm/IQyIUg4/mK0KgMPWwe6IufSdwFxiWlkIx2u0bg9d6
    w/jUsONDR4idmmbCeCFerSd89KnBZzPM9txpm1mvcClvBwXK1a/e7ElLBBQWG4so7lh4jyuEwT1A
    RaP54dmLEs6GSR8NXZ9rZrGWMrYgjrLhSjoWbmqSOcWyG1/xRRMLn5qMZaOG5rA0K+dKz1XcXUJw
    MeMZbGB9gIXcHUX+GtsyTRPerd/81VmIWM3XHPh4SJfPoi8nYddWCIEVzS5DzujpzvSRfgGB8hbp
    nLH3YgnKwWYLbQq46M60TB1P4Q==</aik>
    </tpm_quote_response>
    

**Write asset tag or geo-tag**

POST /tag

The request body content type must be application/json and looks like this:

    { tag: "YTBiMWMyZDNlNGY1ZzZoN2k4ajk=", hardware_uuid: "7a569dad-2d82-49e4-9156-069b0065b262" }

Where the tag value is 20 bytes base64-encoded and the hardware_uuid value is the hardware UUID of the target host.

This API does not return any response body.
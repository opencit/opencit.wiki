#Contents

* [1.0 Introduction](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#10-introduction)
* [1.1 Required Files - Prerequisites](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#11-required-files)
* [1.2 Asset Tag Provisioning Workflow](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#12-asset-tag-provisioning-workflow)
* [1.3 Deployment Topology (Example)](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#13-deployment-topology-example)
* [1.4 Asset Tag Solution Components](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#14-asset-tag-solution-components)
* [1.4.1 Asset Tag Management Service](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#141-asset-tag-management-service)
* [1.4.2 Asset Tag Management UI](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#142-asset-tag-management-ui)
* [1.4.3 Asset Tag Provisioning Agent](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#143-asset-tag-provisioning-agent)
* [1.4.4 Asset Tag Provisioning Image](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#144-asset-tag-provisioning-image)
* [1.4.5 Open CIT Trust Attestation Server](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#145-mt-wilson-trust-attestation-server)
* [1.5 Asset Tag Provisioning Modes](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#15-asset-tag-provisioning-modes)
* [1.6 Asset Tag Provisioning Architecture](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#16-asset-tag-provisioning-architecture)
* [2.0 Creating Tags and Selections](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#2-creating-tags-and-selections)
* [2.1 Creating Tags](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#21-creating-tags)
* [2.2 Creating Selections](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#22-creating-selections)
* [3.0 Asset Tag Provisioning](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#30-asset-tag-provisioning)
* [3.1 “Push” provisioning method](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#32-push-provisioning-method--automated)
* [3.2 “Pull” Provisioning method](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#33-pull-provisioning-method)
* [3.2.1 PXE Image Configuration](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#331-pxe-image-configuration)
* [3.2.2 Asset Tag Provisioning Agent Script (PXE)](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#332-asset-tag-provisioning-agent-script-pxe)
* [4.0 Tag Visibility and Attestation](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#4-tag-visibility-and-attestation)
* [Appendix 2.0 PXE Server Setup Guidelines](https://github.com/opencit/opencit/wiki/Open-CIT-2.0.7---Asset-Tag-Provisioning-Guide#appendix-20-pxe-server-setup-guidelines)

#1.0 Introduction

The Asset Tag Management service leverages Intel TXT-enabled processors to securely write Administrator-defined descriptors to the hardware. These values can be made visible in the datacenter by using the Cloud Integrity Technology Trust Attestation server, and can then be used to provide workload verification, remediation, reporting, and compliance in both public and private cloud environments.

This document details the requirements, components, and procedures for deploying Asset Tags. It is targeted toward Systems Engineers who are proficient with Linux administration, PXE and related technologies, and the Citrix Xen and/or VMware ESXi hypervisors.

For additional information on configuring and managing Open CIT including the Asset Tag service, please refer to the Open CIT Product Guide. For additional details on the new APIs introduced or modified to support Asset Tagging, please refer to the Asset Tag Javadoc.

#1.1 Required Files
The following files and documents are included on the FTP site for provisioning Asset Tags:

**Table - Need To change **


#Prerequisites
An instance of the Open CIT Trust Attestation Service with Asset Tag enabled.
One or more hosts with Intel Trusted Execution Technology (TXT)-enabled processors and active Trusted Platform Modules (TPM).

- An instance of the Open CIT Trust Attestation Service with Asset Tag enabled.
- One or more hosts with Intel Trusted Execution Technology (TXT)-enabled processors and active Trusted Platform Modules (TPM).

#1.2 Asset Tag Provisioning Workflow

![Asset Tag Provisioning Workflow](https://01.org/sites/default/files/users/u26957/ocit_207_atpg_assettagprovisioningworkflow.jpg)

#1.3 Deployment Topology (Example)

![Deployment Topology](https://01.org/sites/default/files/users/u26957/ocit_207_atpg_deploymenttopology.jpg)

#1.4 Asset Tag Solution Components
The Asset Tag solution consists of several interacting components. This section details those components and their 
functions.

#1.4.1 Asset Tag Management Service
This is the underlying service that performs primary Asset Tag functionality. This service hosts the APIs that create Asset Tags and Selections, and generate Asset Certificates. The Asset Tag Management service uses its own independent database but can be integrated with Open CIT to provide visibility and management functionality for the tags provisioned to hosts.

#1.4.2 Asset Tag Management UI
The Asset Tag Management UI is a web portal that provides an easy web interface for the Asset Tag Management Service.

#1.4.3 Asset Tag Provisioning Agent
The Provisioning Agent is an application that runs on a host and provisions tags to the host’s TPM. Currently, only Citrix Xen Server with the Measured Boot supplemental pack installed, and KVM hosts with the Cloud Integrity Technology Trust Agent installed have a Provisioning Agent included. The Agent communicates with the Asset Tag Management Service to request or receive Asset Certificate information for provisioning.

#1.4.4 Asset Tag Provisioning Image
The Provisioning Image is a PXE-bootable OS with the Provisioning Agent included. This allows hosts that are not running Citrix Xen (and therefore do not have a Provisioning Agent of their own) to be provisioned with Asset Tags. This image is used for the “pull” method of provisioning.

#1.4.5 Open CIT Trust Attestation Server
The Open CIT Trust Attestation Server integrates with the Asset Tag Management Service and receives a copy of the Asset Certificates that are provisioned to hosts with their corresponding UUIDs. The Asset Certificates are mapped to their corresponding hosts when the hosts are registered in Open CIT. After provisioning and registration, Open CIT provides visibility for the Tags that have been provisioned to hosts, as well as attestation of the validity of the Asset Certificates.

#1.5 Asset Tag Provisioning Modes
Asset Tags can be provisioned to assets either by “pushing” the Asset Certificate from the Asset Tag Management Service to the asset, or by “pulling” an Asset Certificate to an asset by running a provisioning script on the host. Currently, ESXi hosts can only be provisioned using the “pull” mode, while Citrix Xen hosts can be provisioned using either “push” or “pull.” Detailed steps for each method are provided in the Appendix.

#1.6 Asset Tag Provisioning Architecture
![Asset Tag Provisioning Architecture](https://01.org/sites/default/files/users/u26957/ocit_207_atpg_assettagprovisioningarchitecture.jpg)

#2. Creating Tags and Selections
Tags and Selections represent the core function of the Asset Tag service. A Tag is an arbitrary classification name with one or more potential values. For example, a Tag named “State” might have values like “California” or “New York,” and a tag names “Department” might have values like “Accounting,” “Sales,” etc. A Selection is a set of one or more Tag name/value pairs that will be provisioned to an Asset. For example, you might have a server tagged with a selection like “State: California; Department: Accounting.”

#2.1 Creating Tags
1. Creating a Tag involves creating a name for the Tag and its potential values.
2. From the Open CIT portal, browse to **Asset Tag Management** > **Tag Creation**.
3. Enter a name for the new tag in the **“Tag name”** field.
4. Enter a value for the tag in the **“Tag values”** field and click **“Add”**.
5. Repeat Step 4 to add any additional appropriate potential values for the new Tag.
6. When all desired potential values for the Tag have been created, click the “Save” button to save the Tag.

After Tags have been created, they can be searched using the **Search Tags** function. To list all Tags and their potential values, simply leave all of the fields blank and click the **“Search…”** button.

#2.2 Creating Selections
Creating a Tag Selection consists of naming the Selection, and adding a set of one or more Tags with appropriate values as name/value pairs.

1. From the Open CIT portal, browse to **Asset Tag Management** > **Tag Selection**.
2. Enter a name for your selection in the Name field.
3. If desired, add a description for your new selection in the Description field (optional).
4. To add Tags to the Selection, select a Tag from the Tags dropdown on the left, select a value for the Tag from the dropdown on the right, and click the **“Add”** button.
5. Repeat Step 3 until all desired tags have been added to the Selection.
6. Click the **“Save”** button to save the Selection.

After Selections have been created, they can be searched using the Search Selections function. To list all Selections, simply leave all of the fields blank and click the **“Search…”** button.

#3.0 Asset Tag Provisioning
There are two methods supported for provisioning Asset Tags to Assets. The “Push” method involves creating an Asset Certificate using the Asset’s UUID and a Tag Selection and “pushing” the certificate from the Asset Tag service to the Asset. The “Pull” method involves booting the Asset itself to a provisioning image, which requests a new Asset Certificate from the Asset Tag service using a given Selection.

>**Note:** Currently the “Push” method is only supported for Citrix Xen Server with the Xen Server Measured Boot supplemental pack installed, and Trust Agent hosts. The “Pull” method is supported for Citrix Xen, VMWare ESXi, and KVM.

#3.1 “Push” provisioning method – Manual Certificate Creation
The “push” method for Asset Tag provisioning is initiated by the Asset Tag Management service; the administrator creates a new Asset Certificate and provisions the certificate to a provisioning agent running on the asset. This section describes the steps needed to create a new Asset Certificate and provision it to a host using the Push method.

>**Note:** Because the asset must have a provisioning agent running in order to write the Asset Certificate to the TPM, only Citrix Xen hosts with the Xen Server Measured Boot supplemental pack installed, or open-source Xen or KVM hosts with the Intel Trust Agent installed can currently be provisioned using the “push” method. ESXi hosts must be provisioned using the “pull” method.

Prerequisites:

- One or more Citrix Xen or Trust Agent hosts registered in Open CIT.
- Appropriate Asset Tags and Asset Selections to provision to the host(s) must have been created.

---

1. From the Open CIT portal, browse to **Asset Tag Management** > **Certificate Management**.
2. Type the IP or hostname (as it appears in Open CIT), or the hardware UUIDof the server to be provisioned in the **Hostname** field.
3. Using the **Tag Selection** dropdown, choose the Tag Selection to be provisioned to the host, and click the **Save** button. This creates a new Asset Certificate, and imports it into the Open CIT database. The certificate will be matched to the appropriate host for attestation using the host’s hardware UUID.
4. Under Search Certificates, leaving all fields blank, click Search (this will list all Asset Certificates in the database). You should see a certificate listed with the UUID you entered.
5. To the right of the certificate details, you will see several hyperlinks. Click **Deploy**.
6. Below the certificate list, you will see new fields appear. Enter the IP address or hostname of the host (along with the username and password for an account with root privileges if the host is a Citrix Xen server). Click **Provision**. The Asset Certificate will be provisioned host’s TPM.
7. Reboot the host to complete the provisioning process (the certificate info written to the TPM will not be extended to PCR22 and thus will not be available for attestation until the host’s next boot cycle).

#3.2 “Push” provisioning method – Automated
The “push” method for Asset Tag provisioning is initiated by the Asset Tag Management service; the administrator creates a new Asset Certificate and provisions the certificate to a provisioning agent running on the asset. This section describes the steps needed to automatically generate and provision Asset Certificates for one or more hosts concurrently using identical tags.

>**NOTE:** Because the asset must have a provisioning agent running in order to write the Asset Certificate to the TPM, only Citrix Xen hosts with the Xen Server Measured Boot supplemental pack installed, or open-source Xen or KVM hosts with the Intel Trust Agent installed can currently be provisioned using the “push” method. ESXi hosts must be provisioned using the “pull” method.

Prerequisites:

- One or more Citrix Xen or Trust Agent hosts registered in Open CIT.
- Appropriate Asset Tags and Asset Selections to provision to the host(s) must have been created.

---

1. From the Open CIT portal, browse to **Asset Tag Management** > **Provision Tags**.
2. Select the servers to be provisioned from the **Available Servers** list by double-clicking each server to be provisioned.
3. In the **Tag Selection** box, choose either a pre-existing selection from the **Available Selections** tab, or select **Upload XML** to use an XML file (see the Appendix for XML formatting instructions).
4. Click the **Provision** button at the bottom of the page. This will automatically generate new Asset Certificates for each host using the specified selection of tags, and provision the Asset Certificates to all servers in the **Servers to Provision** list.
5. After rebooting the provisioned hosts, the asset tag information will be available for attestation.

#3.3 “Pull” Provisioning Method
The “pull” method for Asset Tag provisioning is initiated from the host by the Provisioning Agent. The Agent works in two ways: it can send the UUID of the host to receive a pre-generated valid certificate if one exists, or the Agent can send an XML file to the Asset Tag Service, which will create certificates with tag selections according to the options in the XML. In either case, the SHA1 hash value of the resulting certificate is written to the host’s TPM.

The Asset Tag Provisioning Agent must be run from an operating system with certain prerequisites installed, and therefore is provided on an ISO-format disk image (assettag.iso). This image is used with iPXE on a provisioning network to boot to the provisioning image remotely.

#3.3.1 PXE Image Configuration
Prerequisites:

- A working iPXE server with supporting technologies and an NFS share.
- A deployed instance of the Asset Tag Management Service.
- The Asset Tag provisioning image (assettag.iso).
- The TPM for any hosts to be provisioned using the “pull” method must be in the “clear” state with TXT activated.

>**NOTE:** If provisioning a host running the Trust Agent using the Pull method and the host is already registered for attestation in Open CIT, the TPM ownership does NOT need to be cleared. For Trust Agent hosts, simply boot to PXE, allow the script to run, and then boot back into the normal OS.

1. Extract the contents of **assettag.iso** and copy the **“casper”** folder to the NFS share directory on the PXE server.
2. Copy SSL certificate from your Asset Tag Management server (located in **/etc/intel/cloudsecurity/ssl.crt.pem)** to the PXE server and place it in the NFS share directory of the PXE server.
3. On your PXE server, edit **/tftpboot/ipxe/bootloader.cfg** and add the following arguments:

	`atag_cert=’http://<PXE IP Address>/<nfsshare>/ssl.crt.pem’`

	`atag_username=’admin’`
 
	`atag_password=’password’`

	`xml=’<Path_To_XML>’`

	`atag_server=’http://<IP Address>:<Port>/mtwilson/v2’`

>**NOTE:** Replace <PXE IP Address> with the IP address or hostname of the PXE server. Replace <nfsshare> with the path to the NFS share. Replace <IP Address> and <Port> with the IP address or hostname and port of the Asset Tag Management server on the PXE network. See the sample bootloader.cfg below:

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
    imgargs vmlinuz root=/dev/nfs boot=casper netboot=nfs nfsroot=<PXE_server_IP>:/var/www/nfsshare atag_username=’admin’ atag_password=’password’ atag_cert='http://<PXE_server_IP>/nfsshare/ ssl.crt.pem ' atag_xml=’<path_to_xml>’ atag_server=’http://<Asset Tag Server IP>:<Asset Tag Server Port>/mtwilson/v2’
    boot

#3.3.2 Asset Tag Provisioning Agent Script (PXE)
Prerequisites:

- An iPXE server configured as in section 4.3.1
- The TPM of any ESXi hosts or Trust Agent hosts that are not registered in Open CIT must be set to the “clear” state and TXT/TPM must be active.

To provision a host, reboot it and use the Boot Options menu to boot to the provisioning PXE network during startup. The Asset Tag Provisioning Agent script will automatically run when the image loads. The script will contact the Open CIT server and retrieve the latest valid Asset Certificate for the host’s hardware UUID; if no certificate exists, new certificates can be created using an XML file containing host UUIDs and the tag name/value pairs that should be assigned to them; see the Appendix for details on XML creation, encryption, and provisioning.

1. Reboot the host to be provisioned.
2. Enter the boot menu and select the network device on the PXE network. The system will boot and the Provisioning Agent script will run.
3. If the host is running ESXi or Citrix XenServer or is not yet registered in Open CIT, enter the BIOS and re-enable TPM (the script will automatically clear the TPM ownership; **this step is unnecessary for Trust Agent hosts that are registered in Open CIT**).
4. Reboot the host to its normal operating system.


#4. Tag Visibility and Attestation
After tag selections have been provisioned to hosts, the Open CIT Trust Attestation Server can provide visibility and attestation for the tags and certificates. Integration with Open CIT was already performed during the installation process; in the background, the Asset Tag Management service replicates the Asset Certificates into the Open CIT database along with the UUID of the hosts the certificates are provisioned to. Registering a host in Open CIT after the host has been provisioned with asset tags will allow the Open CIT Trust Dashboard to display the tags provisioned to the host, and will allow Open CIT to attest to the validity of the Asset Certificate.

After provisioning is complete, simply follow the standard procedures for whitelisting and host registration in Open CIT (see the Open CIT Product Guide for instructions). After hosts are registered, the Open CIT Trust Dashboard page will show the new Asset Tag trust status; the Asset Tag details can be seen in the Trust Assertion.

![Trust Dashboard Asset Tag](https://01.org/sites/default/files/users/u26957/ocit_207_atpg_trustdashboardassettag.jpg)

The hash of PCR-22 can be seen in the Trust Report.

![Trust Dashboard PCR 22](https://01.org/sites/default/files/users/u26957/ocit_207_atpg_trustdashboardpcr22.jpg)

The Trust Assertion now also contains the Asset Tag information.

![Asset Tag information](https://01.org/sites/default/files/users/u26957/ocit_207_atpg_assettaginformation.jpg)

#Appendix
#Creating an XML for Certificate Provisioning
Asset Tags can be defined for future provisioning using an XML file provided to the Provisioning Agent script. The determination of which Tags will be provisioned to which hosts can be configured in several ways:

- Provide the list of hosts to be provisioned with a set of Tags as a list of one or more hardware UUID values or the IP address/hostname as it appears in Open CIT (use <subject><uuid> to list UUIDs or <subject><ip> to list as the host(s) appear in Open CIT).
- Simply provide a list of the Tags with the <default> block and no <subject> to apply the same set of Tags to all hosts; the <selection> block within the <default> block with no <subject> listed would be used as a default set of Tags to provision to all hosts not explicitly listed.
- The <cache mode=””> setting in the <options> block determines whether a new certificate will always be created during provisioning, or if a pre-existing certificate will be used if one is available. Set <cache mode=”on”> to use an existing, valid certificate when one is available. Set to “off” to generate a new certificate at provisioning regardless of whether there is already an existing valid certificate for the specified host in the database.

Tags are listed in the following format:

    <attribute oid=”2.5.4.789.1”><text>Name=Value</text></attribute>

All Tags listed within a single <selection></selection> block will be provisioned to the same host(s), according to any listed <subject> assignments. If a <selection name=…> is provided, a new selection will be created in the database using the specified name. If the specified selection name already exists, the existing selection will be used; in this way, a <selection name=…> block can be used without any key/value pairs listed in the XML. If no name is specified for the selection, the key/value pairs will still be used to create the certificate, but the selection object will not be saved in the Open CIT database.

The oid “2.5.4.789.1” is required when using the text format “name=value” as shown here. Only one value is allowed in the “name=value” format, but multiple values for the same Tag can be listed in a single Selection (for example, Tenant=Tenant1 and Tenant=Tenant2 can both be applied to the same host by listing both name/value pairs in the same <selection> block).

It’s possible to create attributes other than name=value pairs by using the <der> tag instead of the <text> tag; however, <der> tags are incompatible with the Open CIT UI. The entire asset tag certificate is provided in the SAML assertion, so any provisioned Tags will still be obtainable regardless of which format is chosen.

#Sample XML

    <?xml version="1.0" encoding="UTF-8"?>
	<selections xmlns="urn:mtwilson-tag-selection">
		<options>
		<cache mode="off"/>
		</options>
		<default>
			<selection>
			<attribute oid="2.5.4.789.1"><text>Country=US</text></attribute>
			<attribute oid="2.5.4.789.1"><text>State=NY</text></attribute>
			<attribute oid="2.5.4.789.1"><text>City=New York</text></attribute>
			</selection>
		</default>

	<selection name="ExistingSelection">
		<subject><ip>192.168.1.101</ip></subject>
	</selection>

	<selection name="ExistingSelection2">
		<subject><uuid>21c26a6e-5401-41de-a168-d637e1e1b154</uuid></subject>
		<subject><uuid>f98cabf1-6ab1-47c2-8b5c-e3be3d6865ad</uuid></subject>
	</selection>

	</selections>

#XML Operational Logic and Security
When an XML file is used for provisioning:

1. All <selection> blocks in the XML file are filtered according to validity dates (notBefore and notAfter attributes) and any selections that are not currently valid are ignored.
2. First selection that mentions the target host uuid.
3. First selection that mentions the target host ip or hostname which can be resolved by mtwilson to the hardware uuid.
4. First default selection in the file (one that has no subject elements, only attributes).

---
- The XML is sent from the Provisioning Agent to the Asset Tag Service. If the file in encrypted, the Asset Tag Service decrypts the XML.
- If the <subject> is not a UUID, the Asset Tag Service will look up the host UUID in MtWilson. If the host is not found already registered in MtWilson, no certificates will be created, and nothing will be provisioned to the host.
- If a <subject> is provided that contains no <attribute> listings, MtWilson will search for an existing valid certificate for the specified <subject> and provision that certificate to the host. If no valid certificates exist for the specified host, nothing will be provisioned.
- If an external Certificate Authority is configured (tag.provision.external=true) or the Provisioning Agent has requested asynchronous processing, save the certificate request to the database and return a request id to the Provisioning Agent; the Agent can check back periodically until the request is complete, then download the certificate
- If the Asset Tag Service is configured to auto-import certificates to mtwilson (MTWILSON_TAG_CERT_IMPORT_AUTO=true), this is done immediately upon generating the new certificate. If there is an error importing the certificate into the MtWilson database, the error is logged but does not prevent provisioning.

#Encrypting the XML
When automating the provisioning of asset tags, there may be situations in which the selection of attributes is determined in advance by one person and is provisioned by another person who has access to the hosts for provisioning but is not authorized to change the attribute selections.

This document describes how to create encrypted selection files that can be used in place of plaintext selection files in order to protect the integrity of the pre-determined selections.

#Pre-Provisioning Setup
The following are required to create an encrypted selection file:
- Encryption password from `mtwilson.properties (tag.provision.xml.encryption.password)`.
- Selection XML file.
- OpenSSL command line tools, with optional openssl.org patch #3254.
- The `encrypt.sh` script provided with the asset tag service.

The asset tag service automatically generates a file encryption password during installation and stores it in the Open CIT configuration file `mtwilson.properties`. This password will be used to encrypt the selection XML file and also to decrypt it.

The asset tag provisioning service allows exporting a selection file in XML format. Support for exporting the selection file already encrypted is planned for a later release. Alternatively, users may create selection XML files using another process. An XSD for the selection XML files is available.

The OpenSSL command line tools include the `enc` command which is used to encrypt files, and the `dgst` command which is used to provide an integrity digest for the selection. OpenSSL patch #3254 provides command-line support for PBKDF2 algorithm and setting the iteration count for both the older password algorithm and the new PBKDF2 algorithm. The patch was prepared against openssl-1.0.1f.

#Encrypting the Selection XML File
In this section, it is assumed that `openssl` and `encrypt.sh` are in the $PATH, and that the asset tag attribute selection file is in the current directory in a file named `selection.xml`. It is also assumed that the encryption password is known and in the following example will be represented as the word password.

The following commands will generate an encrypted file using the chosen password:

    export PASSWORD=password (this must be the password from tag.provision.xml.encryption.password in mtwilson.properties)

	encrypt.sh -p PASSWORD selection.xml.enc selection.xml

If you are using OpenSSL without patch #3254, add the --nopbkdf2 option:

    encrypt.sh --nopbkdf2 -p PASSWORD selection.xml.enc selection.xml

The content of the output file `selection.xml.enc` looks like this:

    Content-Type: encrypted/openssl; alg="aes-256-ofb"; digest-alg="sha256"; enclosed="application/zip"

	Date: Fri Feb 7 12:16:30 PST 2014

	U2FsdGVkX1+/wg16dCIvM5w7fyBcXvTmtIBsvB5NqsyHMqVR2lqCaNbQGaVW42WE
	yn46ncwOqccL1OlB5BtECB9I5WCl8Qb8OQzrMTZ+Wxwy4R28/1tzSMOEyOBbXMCY
	/ltf+qlVdNUqU/tSSZusSWCPnxclcF9v8O0vodmrcas+5d9QU2Z4yJH2ZuknP/Ji
	8yYIRxge8UzsoG+AVwmoBk4ZWhzH6A5Lc/T1o0/uIw4M//2+cDCnGduuSLFrL1+q
	mO1xb/hP7Zgjk+9wRLPGYpjM2h58Vqf8WWD/DqMwGE07mlN8lS4gnkn6OmWj2dq5
	nyHUrueiWaz81cbx4PTdcPCnzHryYBsW1YXDCru8JHba67owoYNx8CXalNkDfAu+
	CnvitWqmSPJPvFHr6QbBzE/ziPRIzzYoRFksOmzkMjfsugdy8015PI9h36SUQc9Q
	y85ujORHb1yTt3hAYM0tpc3eYOF/rqEID4lwuzNvlbPyTV6tZO18/kxiejNMKqFd
	Nbx2Tn+fopG1tIujUPhneBqK7DHMDSGvgWcVl6CCgA0bPm6hcZ8MoDywHcJK86yg
	55cJwRwMEHt/PtV94JU//c+Nckq3nltuQTe17+bUTHTgmY1rvone93HV7R1jV5c3
	sVPXglBsFyhUax4l2YFXuXKSiiPXacUvWBg6oY7NCYhXcI4U+GSWJ65ADYSoxlcj
	EtdiG33kOS3L5vYUBJMHzmZVaqIR3iw2Za35cT5g+iagThudKcI=

#Decrypting and Verifying the Selection XML File
This step is performed by the asset tag provisioning service upon receiving an encrypted selection file. You can perform the same step in order to decrypt a previously encrypted selection XML file.

In this section, it is assumed that `openssl` and `decrypt.sh` are in the `$PATH`, and that the encrypted asset tag attribute selection file is in the current directory in a file named `selection.xml.enc`. It is also assumed that the encryption password is known and in the following example will be represented as the word password.

The following commands will generate an encrypted file using the chosen password:

    export PASSWORD=password (this must be the password from tag.provision.xml.encryption.password in mtwilson.properties)

    decrypt.sh -p PASSWORD selection.xml.enc
    
    ls selection.xml.enc.d

The decryption script does not need a --nopbkdf2 option because it determines automatically from the encrypted file whether PBKDF2 should be used.

The decryption script creates a directory named `selection.xml.enc.d` into which it extracts the original selection file `selection.xml`. You may also see other files adjacent to `selection.xml` with `.sig` and `.sig.doc` extensions. These are used for the integrity check.

If the decrypted file fails the integrity check the decryption script will print a message like this:

    Message failed verification: selection.xml.enc.d/selection.xml

#Provisioning Usage
When deploying asset tags using the provisioning agent, simply select the encrypted selection file instead of a plaintext selection file. The provisioning service will automatically recognize that it is encrypted and attempt to decrypt it using the password in `mtwilson.properties`.


#Provisioning using an XML
Provide an XML file in the PXE configuration options; the XML will be sent from TPA script to the Open CIT server for processing.

#Asset Tag Configuration Variables
Located in mtwilson.properties:

- [`tag.provision.external=false`] whether to use external CA instead of the built-in CA; when set to true, tag certificate requests will be stored for an external CA to poll them and post back the approved certificates, and provisioning agents are required to poll the server for approved certificates.
- [`tag.provision.nocache=true`] applicable only when using the built-in CA and cause the CA to always generate new certificates for incoming requests, even if an existing valid certificate for the same subject is already in the database; set to false in order to enable pre-provisioning of certificates and still allow generation of new certificates when no matching certificate is available.
- [`tag.provision.xml.encryption.pasword=(auto)`] the password used to encrypt the XML files used for tag selection during provisioning; encrypting XML files allows the asset manager to create tag attribute selections to be used for one or more hosts with confidentiality and integrity.
- [`tag.provision.xml.encryption.required=false`] when enabled requires all tag selections used in provisioning requests to be encrypted that is, enforces that only the administrator is able to select tags for new certificates.
- [`tag.provision.selection.default=(none)`] specifies a default selection on the server to use when a certificate request does not specify any selection to use; if it is not set then a default selection will not be used and requests must specify a selection.
- [`tag.provision.autoimport=true`] whether new tag certificates should automatically be imported to Open CIT; also requires Open CIT settings to be configured such as mtwilson.api.baseurl
- [`tag.validity.seconds=31,536,000 (~1 year)`] the validity period for new tag certificates.
- [`tag.issuer.dn="CN=mtwilson-tag-ca"`] the distinguished name of the issuer to display on tag certificates.
- The list of trusted tag certificate authorities is in a file called “`tag-cacerts.pem`” in the Open CIT configuration folder.

#Appendix 2.0 PXE Server Setup Guidelines
While there are many possible ways to configure PXE, the steps below detail the configuration of an iPXE server as a reference for using PXE with the “pull” method of Asset Tag provisioning. Follow the steps provided in Section 4.2.1 after installing the basic iPXE services to configure the iPXE server to serve the Asset Tag Provisioning image.

Prerequisites:

- A virtual machine running Ubuntu 11.04 LTS.
- Internet access.

---
    $ sudo apt-get install gcc,binutils,make,perl,Syslinux,zlib 

    $ sudo apt-get install binutils header files 

    $ sudo git clone http://git.ipxe.org/ipxe.git 

    $ cd ipxe/src $ make $ make everything 

    $ cd usr/lib/ipxe # copy bootloader.cfg undionly.kpxe boot.cfg mboot.c32 undionly.cfg to ipxe directory 

    $ apt-get install isc-dhcp-server nfs-kernel-server tftpd-hpa
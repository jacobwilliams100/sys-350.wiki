# ESXi Installation and Setup

First, make sure your baremetal unit is on, and ethernet is plugged into the IPMI port. This is necessary for access. While you are at it, connect ethernet cable from port 0 (bottom left) to gateway.

![PXL_20240906_225211679](https://github.com/user-attachments/assets/a0f8442f-2071-4c17-b6ff-b433d9c5b3cc)

Access the SuperMicro management GUI via web browser using your assigned IPMI address. Your login credentials should have been emailed to you.

![image](https://github.com/user-attachments/assets/cb20d5cd-3149-4a86-a06e-bf29ba997e7e)

Make sure a bootable ESXI USB is plugged into your server's USB port, then access the unit's CLI under Remote Control->iKVM/HTML5

![image](https://github.com/user-attachments/assets/2cff24ed-52dd-4191-bd4c-a5bfc77be394)

![image](https://github.com/user-attachments/assets/b13a0075-2ac7-481a-b379-f7aa1394f577)

![image](https://github.com/user-attachments/assets/1d69cb01-a104-4e07-9eab-42967a6d472d)

Restart + Use F11 to boot into USB

![image](https://github.com/user-attachments/assets/8c935ba0-0e23-46b3-b69b-152376324663)

Installation is fairly intuitive. 

![image](https://github.com/user-attachments/assets/5d38dfe4-0b3e-4c78-872a-019ce0fe3a99)

![image](https://github.com/user-attachments/assets/2e85efa0-64af-4874-a0fb-d2d132574152)

![image](https://github.com/user-attachments/assets/cdca848d-3710-4de4-8978-fb869dbe5308)

Install on the smallest drive if you have multiple.

![image](https://github.com/user-attachments/assets/fdd240f5-9ffb-41de-892d-d0586672118c)

![image](https://github.com/user-attachments/assets/bd8c964d-90c8-4a91-b2a6-161432bf09b3)

Don't forget your password! It will be irrecoverable and you will have to start over!

![image](https://github.com/user-attachments/assets/4f24737c-36e0-4596-835e-c798d69b7920)

![image](https://github.com/user-attachments/assets/04adb526-f55f-4d32-b08c-1937594e6bd6)

![image](https://github.com/user-attachments/assets/e0ce8ddf-bcb4-4742-9a11-f7270368e5eb)

Like the warning says, take the bootable USB out before you reboot into your new installation!

![image](https://github.com/user-attachments/assets/abf1072c-0f06-4c80-9469-921fd33b7e48)

![image](https://github.com/user-attachments/assets/f2f85146-6be0-4184-8a61-01aa0bef3402)

![image](https://github.com/user-attachments/assets/c058d7ae-a3fe-49ff-a20a-441125d7d653)

Configure your static IP (ESXi tab on assingment sheet) and DNS (192.168.4.4, 192.168.4.5) and default gateway (192.168.3.250) and DNS suffix (cyber.local)

![image](https://github.com/user-attachments/assets/5beb33b5-9328-4b02-b9e9-e053a3b60d94)

![image](https://github.com/user-attachments/assets/430e9958-b0d7-422c-8912-d678a38a380a)

![image](https://github.com/user-attachments/assets/749fd8ff-936f-407a-9b1e-cfcf308a6e07)

![image](https://github.com/user-attachments/assets/0f523cdc-371b-476d-b8c6-5a14f59b63be)

Restart and Test management network to make sure its working.

![image](https://github.com/user-attachments/assets/367aa21f-1712-4d30-a3ad-db0867150ccd)

Now that installation is complete, we can access the server via VMWare ESXi Host Client.

The username will be "root" if you used the default, use the password you entered earlier.

![image](https://github.com/user-attachments/assets/cf673bc8-5672-4ca4-89d3-1631d3b981f1)

![image](https://github.com/user-attachments/assets/65975801-2218-414b-a100-51af29477d8b)

# Configuring Datastores

Rename the datastores to the format "datastoreX-superY" where X is the datastore number and Y is your super#.

![image](https://github.com/user-attachments/assets/e52a9a5d-8b6f-4c81-af78-37c13a9d72e0)

![image](https://github.com/user-attachments/assets/95e9bbbd-b612-4799-aedb-3daa2ea18978)

Open datastore browser and create a new "isos" directory

![image](https://github.com/user-attachments/assets/afaff542-b24d-4693-b9d1-d5d1518ec5de)

Upload the .isos for Xubuntu and pfsense to the isos folder

![image](https://github.com/user-attachments/assets/6f2e17bf-f9de-4a4c-9596-52c73c0dc89e)

# VSwitch Configuration

Now we will create a vswitch called 350-internal.

Default settings, no uplink necessary

![image](https://github.com/user-attachments/assets/50179f0b-efa3-469e-953f-37f1a16d7d60)

Add associated Port Group

![image](https://github.com/user-attachments/assets/c4260684-7ad5-4811-abfd-a9b62ecd74ae)

# pfSense Firewall (part 1)

We will create a new VM for this

![image](https://github.com/user-attachments/assets/2bef2965-07ea-4afc-b36d-eb67dd9515b7)

Needs EXSi 6.5 and FreeBSD 64-Bit

![image](https://github.com/user-attachments/assets/b9adc269-5d31-45b4-ad58-3c80f4d90347)

- 2GB RAM

- 8 GB Storage (THIN!)

- 2 NICS (VM Network and 350-Internal)

- For CD/DVD Choose Datastore ISO File and pick the pfSense ISO from the isos folder in the datastore.

![image](https://github.com/user-attachments/assets/04717ccf-fd4e-494c-b7ee-c23bb53aa68a)

![image](https://github.com/user-attachments/assets/b6eb4b1d-85ec-4288-8de8-0c849856965d)

You should be able to start installation. Defaults are fine.

![image](https://github.com/user-attachments/assets/0f446135-c3f0-461d-89d2-6e56bab070b8)

![image](https://github.com/user-attachments/assets/13fa6874-7871-40c5-b636-86174847dba2)

![image](https://github.com/user-attachments/assets/2d007864-0b1c-4f57-8fb9-4a3f393a1c12)

![image](https://github.com/user-attachments/assets/82a5edad-82e7-4d6e-8f67-aed9d5e81bc2)

![image](https://github.com/user-attachments/assets/39739648-065c-40e7-bc9e-1058f60b922e)

You only need to worry about options 1 and 2 for now.

Turn off IPV6 and DHCP, we don't need them for now.

em0/vx0 is WAN (external), IP address is on class assignment sheet, don't forget /24 on end for 255.255.255.0 subnet

gateway is 192.168.3.250

em1/vx1 is LAN (internal), IP address should be 10.0.17.2/24

![image](https://github.com/user-attachments/assets/7beffd6a-22ff-401b-9b14-be94d4dc2ec6)

![image](https://github.com/user-attachments/assets/5b901ebf-de8e-446a-a758-45a8523dd059)

Now take a snapshot for good measure!

![image](https://github.com/user-attachments/assets/4497a9b9-0955-4fe3-8c7e-f6cd7bb4d580)

We will come back to this after we set up mgmt1.

# LAN Management Workstation (mgmt1)

Similar steps to pfsense VM, except it is Ubuntu-based this time.

NOTE: I accidentally named this "ubuntu" initially. It should be called mgmt1. It doesn't really matter but for the sake of consistency, this should be named mgmt1.

![image](https://github.com/user-attachments/assets/9ebb225d-1f61-48f1-a022-251fc7dbf4c2)

Specs:
- 2 CPUS
- 5GB RAM
- 30GB storage (thin provisioned)
- Place on "VM Network" for now

![image](https://github.com/user-attachments/assets/cd723283-c8b3-4337-b5ee-445662851be2)

For Boot Device, choose the Xubuntu iso from the isos folder of the datastore.

![image](https://github.com/user-attachments/assets/5437f890-1728-4734-b579-ffbb7bb50f00)

Make sure to enable minimal installation.

![image](https://github.com/user-attachments/assets/6e32e723-1be1-4ded-9a49-4b74d312c32d)

Make a generic account

![image](https://github.com/user-attachments/assets/3cddf30d-085c-4646-9779-98a68da40425)

Installation might take a while (20-30m in my experience) so feel free to work on something else for a bit.

When installation is complete, restart but don't forget to remove the virtual installation media

![image](https://github.com/user-attachments/assets/b95512cf-0f9e-4212-947b-6b7e0c9c64f0)

Now is a good time to grab an initial snapshot

![image](https://github.com/user-attachments/assets/9b7ee7ad-b97e-464f-87a2-b81879b05032)

Now move xubuntu from VM Network to 350-internal

![image](https://github.com/user-attachments/assets/1b1ce295-2c25-4a8b-995e-42e93a8b6736)

Go into Xubuntu and configure the following network settings using CLI or GUI:

- IP Address of 10.0.17.100/24

- Gateway is 10.0.17.2 (this is fw01)

- DNS is 1.1.1.1

You should be able to ping 10.0.17.2 as well as the internet.

![image](https://github.com/user-attachments/assets/450d0d03-5257-4ae0-9235-bb6c2cdf0e30)

# pfSense Firewall (part 2)

Still within fw01/Xubuntu, open firefox and navigate to 10.0.17.2 and log in with default credentials

username: admin

password: pfsense

![image](https://github.com/user-attachments/assets/add0abe3-827d-425d-a0e0-5e05694d703d)

Change the password for good measure

![image](https://github.com/user-attachments/assets/495f1a28-a53a-40cd-84a4-c17fcc013a57)

We will use the pfsense setup wizard to finish configuring this 

![image](https://github.com/user-attachments/assets/79e386d6-8c58-4c68-8401-23e3f5bfcf37)

Page 1 settings:

Hostname: pfX, where X is your super number

Domain: yourname.local

Primary DNS Server: 1.1.1.1

![image](https://github.com/user-attachments/assets/4cbc53d9-e2c7-412e-83f5-aff3408954dc)

Uncheck Unblock RFC1918 Private Networks (page 4)

![image](https://github.com/user-attachments/assets/90f9ea82-0089-462d-9244-e4c926e2d0b3)

Everything else default.

![image](https://github.com/user-attachments/assets/277cb21f-3a08-4c14-8faa-31e396d7787e)

# Deliverables

## Deliverable 1: Screenshot showing successful login to your ESXi host with IP in screenshot (address bar)

![image](https://github.com/user-attachments/assets/6c8fcdc2-cbb2-4ae4-80b3-afcbeb4b122b)

## Deliverable 2: Screenshot showing your two datastores, where the second one has a directory of two iso files

(only one datastore because only one phsycal storage installed on super19)

![image](https://github.com/user-attachments/assets/3f196901-479b-483f-a824-85b709e9fc7b)

## Deliverable 3: Screenshot showing your virtual switch and associated port group

![image](https://github.com/user-attachments/assets/c999420f-f454-41f2-848a-2c1bebb8ed85)

![image](https://github.com/user-attachments/assets/8fa070c0-a9a8-4b79-90e8-d0f539a78824)

## Deliverable 4: Screenshot from your mgmt1 box showing your 10.0.17.0/24 address as well as your successful ping to an internet host

![image](https://github.com/user-attachments/assets/cef0b0d4-da55-4d3c-8b2c-a1bc8d49dcc6)

## Reflection:

This lab was kind of tough but I figured everything out in the end. I did not encounter any massive issues, but I encountered smaller ones at basically every step. I was able to solve them all by asking my classmates and instructor for help, or by doing simple web searches. I am entering this course un familiar with the subject matter, so I made some very simple mistakes like not realizing the IPMI port was separate from the NICs, and not knowing the difference between the ESXi web client and the vSphere web client. However, I felt confident  configuring the systems I was familiar with, such as pfSense and Xubuntu, where I encountered comparatively fewer issues. For me, this assignment was a crash course in working with baremetal server hardware, ESXi and VSphere; I learned so much from doing it, and I feel more confident going into the next Milestone.
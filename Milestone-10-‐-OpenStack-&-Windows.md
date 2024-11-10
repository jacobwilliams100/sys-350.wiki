Builds off lab 8

## Prerequisites

We must Enable IP Forwarding

use ```sysctl -w net.ipv4.ip_forward=1```

![{0976931E-B89B-461C-8527-D93275F29656}](https://github.com/user-attachments/assets/843b8919-1b6e-4ee3-be5f-f71ce32aa50c)

Update the settings so it persists after a reboot, do ```nano /etc/sysctl.conf```

and uncomment this line:

![image](https://github.com/user-attachments/assets/b1b4d702-30ec-496f-8ec4-132d5f570155)

## Dependencies and KVM

We must install KVM-based VM manager. Start by upgrading packages with ```sudo apt upgrade```

![{DAF6460A-42A5-4EE9-B9E5-E35B37430AD0}](https://github.com/user-attachments/assets/c72a2a8b-8e8a-46a1-aaa9-dedb7698e80c)

Then run these commands to install dependencies:

```sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager```

```sudo systemctl is-active libvirtd```

![{A4DFFF95-6766-4D16-8430-851E2B97E1F7}](https://github.com/user-attachments/assets/259e92fc-6661-47b3-9d57-7d4c4de9a2e4)

![{27C3E19A-1323-4670-A123-F9665FCBD2CC}](https://github.com/user-attachments/assets/b3eda7af-e324-475c-9d92-815efc00a49d)

![{58CA16AA-04A7-4C9F-AC9B-AD69F889F747}](https://github.com/user-attachments/assets/a4b2ceec-2419-4507-a7be-09b4511aa2f2)

Add your user to the libvirt group with ```sudo usermod -aG libvirt jake```

![{BDF2DFF4-278B-4153-AC53-12742C57E46A}](https://github.com/user-attachments/assets/6eb9152c-f441-4333-8f58-b1de014b4937)

You will need to relog to activate the permissions.

Open the KVM Virtual Machine Manager with ```sudo virt-manager```

![{4025928C-FE83-4F5C-A647-DEBCBDBCD71D}](https://github.com/user-attachments/assets/c9112a9c-676a-4f5f-a512-53f3cdaca05c)

## Deliverable 1. Provide a screenshot showing your running KVM. Show it with some proof you are on your super.

![{CEDCC6C0-BE22-4B7C-B293-A902D08C4F21}](https://github.com/user-attachments/assets/2b152fba-84cb-4abd-9a06-225b815f92ab)

# Image Creation

## Downloading Necessary Files

Go to ```https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso and download``` ```virtio-win-0.1.262.iso```

![{B3A85BAD-A9C6-4E05-A28A-5091B96D36EA}](https://github.com/user-attachments/assets/c18a10e3-dea7-4fe1-9d43-b50a3d7fbbcf)

Then go to ```http://192.168.3.185/files``` and download ```en-us_windows_server_2019_x64_dvd_f9475476.iso```

![image](https://github.com/user-attachments/assets/3e460057-5dd1-4264-b6e7-7a9c6c2caa3f)

Move both files from ```/home/jake/Downlaods``` to ```/var/lib/libvirt/images/``` (necessary for permission reasons)

![{58BC3227-1B4C-4E50-A4A3-AF1EE7D62521}](https://github.com/user-attachments/assets/3b938bbc-2812-49e1-81fa-e28de6cf112b)

## Building the Base Image

Back in virt-manager, Click "Create New Virtual Machine"

![{E1C9F62D-920F-4499-9590-C06D030F12FE}](https://github.com/user-attachments/assets/41aa88bc-6428-4a22-930e-ca3488ef4ee6)

choose local install media, and pick /var/lib/libvirt/images/en-us_windows_server_2019_x64_dvd_f9475476.iso

![{A0A1B927-AEA2-409E-85F0-5B6ADB9DF0A3}](https://github.com/user-attachments/assets/7763419c-0cab-46bc-a755-9264219015bc)

Bump up the RAM to 4096

![{69A18F7F-7E4F-4ED7-9BE3-57DDEC9B6D2C}](https://github.com/user-attachments/assets/f9c1f06a-1794-4ab4-8543-4cf7f18d1987)

Pick "Select or create Custom Storage" and Manage

![{E332339E-56CC-48BB-BAC6-EA237C0C6FD3}](https://github.com/user-attachments/assets/1856128d-2bf4-4d4f-8725-5249a8b571f6)

![image](https://github.com/user-attachments/assets/f29b9f27-1724-46c3-9dff-ec5da3c964e4)

Then create a new volume

![image](https://github.com/user-attachments/assets/60813b1a-8905-48ea-99c5-5099135e8289)

"raw" format, 25GB

![image](https://github.com/user-attachments/assets/e9f38ca0-116c-4479-adca-2e740bc90037)

You need to "Customize configuration before install"

![image](https://github.com/user-attachments/assets/f0075d1f-05ac-4487-8c3a-0e1b0408ae1f)

Change the SATA Disk 1 Disk Bus to ```VirIO```

![image](https://github.com/user-attachments/assets/554afd43-34da-4d73-a994-010f54d1a454)

Make sure SATA CDROM 1 points to The Server2019 iso

![image](https://github.com/user-attachments/assets/7c76ae1f-da43-44dc-a132-23923acfe799)

And add another "SATA CDROM 2" that points to ```virtio-win.iso```

![image](https://github.com/user-attachments/assets/83ab7a53-68fb-47df-b343-8c89255ab88d)

Set your NIC's device model to VirtIO

![image](https://github.com/user-attachments/assets/cf863536-57c5-4bf2-b6f3-112e808c2793)

Now you may go ahead and start the installation

![image](https://github.com/user-attachments/assets/8113cb8e-5c1b-467d-9021-f0785d91dfc0)

We want Standard (Desktop Experience)

![image](https://github.com/user-attachments/assets/d0d7fbbf-5d77-41b7-86c4-3530754a3ff9)

When you get to the storage page, rescan, look for driver, and pick 2k19

![image](https://github.com/user-attachments/assets/c05bccae-7b95-4950-86eb-662a9c855e95)

Install on the 25GB drive we created earlier

![image](https://github.com/user-attachments/assets/0ce9bd29-e3dd-4bdf-8890-ea1166df86bb)

This will take a few minutes.

![image](https://github.com/user-attachments/assets/321dd051-6a08-41b8-90cc-aa6fcf1781a2)

If it resets properly, then it worked. Go ahead and set a password.

![image](https://github.com/user-attachments/assets/b9e1bd03-d06d-4616-a2e9-21f01063ae57)

Install the VirIO drivers using CD Drive E

![image](https://github.com/user-attachments/assets/bac24f2f-29fc-45d7-8385-1428a1b2ff07)

You should now be able to get online

![image](https://github.com/user-attachments/assets/d9b252d8-3b80-4034-a89e-9a94e7b2f51d)

Now open admin powershell and do ```sconfig```

Set time to EST

![image](https://github.com/user-attachments/assets/51ae63fb-d39f-4cba-96c7-aed2529414bd)

Normally we would want to update the OS now but we will put this off til after the lab and run it overnight in case it takes forever.

Set updates to manual

![image](https://github.com/user-attachments/assets/3800da25-a9a4-4dd1-91c2-1e0f21db8700)

Still in powershell, run ```Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP``` to configure RDP execution policy

and execution policy with ```Set-ExecutionPolicy Unrestricted```

![image](https://github.com/user-attachments/assets/6a139243-b08b-47b6-91bf-0d20ec00e42d)

Now enable Remote Desktop by going to Control Panel->search "remote"->Allow remote access to your computer

select "Allow remote connections to this computer" and uncheck "Allow connections only from..."

![image](https://github.com/user-attachments/assets/6603d5d4-8d36-464a-b2f0-9f24eb512a37)

Install virtio-win-guest-tools from Disc E

![image](https://github.com/user-attachments/assets/93113474-1a05-423c-963a-1ac26e17acbe)

Now download and install Google Chrome (it is located on the fileserver at http://192.168.3.185/files)

![image](https://github.com/user-attachments/assets/e5d69908-5a01-499f-b102-a54819892bf0)

Run CloudBase Init, downloading the installer from ```https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi```

![image](https://github.com/user-attachments/assets/c27e6f04-dc18-45f4-8a13-ea803dacc217

![image](https://github.com/user-attachments/assets/2710585a-b447-40ce-8d5d-7b12b5825214)

Make sure to set the Serial Port to COM1 and enable run cloudbase-init services as localsystem

![image](https://github.com/user-attachments/assets/1aca5000-5926-4170-b065-ea4b98fdcdaa)

Then go ahead and install

When it's done, check both boxes and click "Finish"

![image](https://github.com/user-attachments/assets/4f66305f-4dd5-4802-ae29-f3da2ab2aa08)

## Image Import into Openstack

When the VM shuts down, we must make some changes in OpenStack

Log in, go to Networks, create a new network called ```sys350``` 

![image](https://github.com/user-attachments/assets/d3b2e7bb-7084-4dc8-aa4a-af2f56f9b7d0)

Create a subnet with the same name, and pick a range of IP addresses and a gateway

![image](https://github.com/user-attachments/assets/228e8dea-a12e-4544-9d30-732ae34d024a)

Enable DHCP

![image](https://github.com/user-attachments/assets/e1cf5f24-c0d1-4abe-a384-ac6ea778a0c8)

Assign the sys350 subnet to test-router

![image](https://github.com/user-attachments/assets/df6454fb-0383-45c8-865d-b75f7645d501)

Go to Compute->Key Pairs and Create Key Pair, call it sys350 and download the .pem file

![image](https://github.com/user-attachments/assets/6033bc76-e8d1-4ab9-be58-cdb0190e7cfd)

![image](https://github.com/user-attachments/assets/fed12b7c-ccac-4d28-8686-c313927e7793)

Go to Network->Security Groups and Create Security Group, name it sys350securitygroup

![image](https://github.com/user-attachments/assets/8e121bd9-bccc-454e-a713-e55eee0a55b8)

Add Rules for SSH, RDP, ICMP

![image](https://github.com/user-attachments/assets/647c26a7-c49b-4564-8dee-771836c410df)

Create new floating IPs via the command line for our new system to use with ```microstack.openstack --insecure floating ip create external```

![image](https://github.com/user-attachments/assets/b63583b1-dc6e-498f-870d-82c2c268ebb3)

Copy /var/lib/libvirt/images/win2k19.img to /home/jake/Desktop, then remove protections from it with ```sudo chmod 777 win2k19.img```

![image](https://github.com/user-attachments/assets/1a35278f-7393-4380-9ecd-410e96e53fcf)

Import the image into openstack with:

```sudo microstack.openstack --insecure image create --disk-format raw --min-disk 0 --min-ram 0 win2k19.img --public winsrv2019```

![image](https://github.com/user-attachments/assets/a4dc04b8-a327-44ef-9a15-6a0a2e37135d)

Create new flavor "mediumbigsys350" matching specs from earlier with ```microstack.openstack --insecure flavor create --ram 4096 --disk 30 --vcpus 2 mediumbigsys350```

![image](https://github.com/user-attachments/assets/02282c5f-8e71-4de3-9d5f-b53dd41b2869)

Now launch a new instance using the winsrv2019 image and mediumbigsys350 flavor with the following command:

```microstack.openstack --insecure server create --flavor mediumbigsys350 --image winsrv2019 --network sys350 --key-name sys350 sys350-serverinstance```

![image](https://github.com/user-attachments/assets/4f64fc76-1d58-4ba4-90bd-60ca510915eb)

The new instance should now be available in the web UI under "Instances"

Now add the instance to the security group with:

```microstack.openstack --insecure server add security group sys350-serverinstance sys350securitygroup```

![image](https://github.com/user-attachments/assets/3d7018cf-8c21-4993-b670-4e4322a91d6d)

And as we can see in the Web UI, sys350securitygroup has been assigned to sys350-serverinstance

Add the floating IP from earlier to sys350-serverinstance with ```microstack.openstack --insecure server add floating ip sys350-serverinstance 10.20.20.214```

![image](https://github.com/user-attachments/assets/0eb0d99c-f176-4897-81b7-7f8f15837598)

As we can see, it is now attached in the Instances screen of the web UI

![image](https://github.com/user-attachments/assets/b415250f-c5db-4309-9fe8-70da0f9df722)

We can now open the instance in the web GUI-

I had a lot of trouble with getting this page to load. I kept getting "The connection was reset". To solve this, I restarted the spiceworks service with ```sudo snap restart microstack.nova-spicehtml5proxy```

ctrl+alt+delete, set a new password if asked

![image](https://github.com/user-attachments/assets/5484e8fe-0d88-4dfb-a9c9-2d861d9cb384)

Now for Testing...

## Deliverable 2: Provide a screenshot that shows:
* Instance page with sys350 Server 19 instance Active
* Instance created with your customized flavor and keypair
* Fixed and floating IP address allocated to the instance
* Terminal open to show you are on your Ubuntu with your name & super’s unique IP

![image](https://github.com/user-attachments/assets/294c938e-edde-4543-9684-bb4c2ffd3c90)

## Deliverable 3: Provide a screenshot that shows your instance and floating IP along with successful ping to the floating IP

![image](https://github.com/user-attachments/assets/09050408-fc1b-4b0a-851c-6326f031ddcd)

NOTE: you will need to enable response to ping in sconfig if you didn't before. Not difficult.

Now install Remmina RDP client with ```sudo apt install remmina```

start up remmina by simply typing ```remmina```

We add the Administrator user with password from earlier, floating IP, port 3389

![image](https://github.com/user-attachments/assets/ea8c0502-115f-4595-a5ac-2e4ecf20c474)

It works!

![image](https://github.com/user-attachments/assets/28f79d85-dbdc-4638-a6a8-c24ed80fa16d)

## Deliverable 4.  Provide a big happy screenshot similar to the one below that shows:
* All Instance details
* security groups, the two ip addresses
* A remmina session to your instance 
* Show the remmina connections ip address
* A ping from your Windows Server to your Ubuntu host (superX)
* A ping from your Windows Server to the internet
* A terminal window on your Ubuntu host (superX) showing:
** your Freeman IP address
** a ping to the floating IP of your Server19 instance
* and a partridge in a pear tree (doesn’t count towards grade)

![image](https://github.com/user-attachments/assets/0c7a01ac-073e-4059-bfcf-6288ad7f4e20)

## Description of Networking

In this lab, we used Microstack to create a virtual network for the windows server VM to connect to the host machine and the outside internet. We can get an idea of this by looking at the Network Topology Page on Openstack's web UI.

![image](https://github.com/user-attachments/assets/118aad7a-14fc-4bc2-b4a6-2b7fe4670a86)

We can ignore the test network, it's unrelated to this lab. The sys350 virtual network connects the VM sys350-serverinstance to the test-router virtual router. test-router, in turn, connects to another virtual network "internal". sys350-serverinstances possesses a floating IP (10.20.20.214) on "external" as a type of virtual IP for hosts outside of the sys350 virtual network to reach it. The "external" network uses the ESXi host (running Ubuntu) as its gateway, which is why we can ping the virtual IP from it. Since the ESXi host is connected to the internet via the room gateway, the external and sys350 networks within it may use it to reach the internet.

## Reflection

Overall, I enjoyed this lab. Windows on Openstack feels like a bit of a workaround compared to the relatively painless process of creating a Windows VM on VCenter. It relies on so much middleware to get going, and even then, not everything worked as expected (for example, CloudBase did not initialize properly so I had to create a new password on login). However, unlike VCenter, once it got going, it did so reliably, without disconnecting every couple of minutes. I like that it is perfectly viable to use OpenStack from both the CLI and web UI interfaces. Sometimes when I struggled to get a CLI command to work, I would do the task using the web UI (and vice versa).

I encountered two major issues during this lab but I was able to troubleshoot both of them relatively easily. The first came when I was unable to load the Spice JavaScript Client from the OpenStack web UI. I do not know what was causing the issue, but simply restarting the microstack.nova-spicehtml5proxy service seemed to solve it. The other issue was that I could not ping the Server2019 VM from my ESXi host. This is an issue that I learned about in SYS-265; Windows Server does not automatically respond to pings, you need to enable it under remote settings in sconfig.
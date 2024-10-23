# 1. Add 2 new networks on your host- DMZ and MGMT 

Creating VSwitches

![image](https://github.com/user-attachments/assets/f5f78122-ae20-4b02-a955-6ea9bb2cb238)

and associated Port Groups

![image](https://github.com/user-attachments/assets/94123088-bfaf-4fee-9f72-7ef056e86978)

shut down pfsense firewall and add two network adapters, for 350-dmz and 350-mgmt

![image](https://github.com/user-attachments/assets/30d5e4ce-4ea7-4edb-88a2-4473b2e7fe06)

Start it back up and see if the new adapters are available

![image](https://github.com/user-attachments/assets/9427f51b-69fb-4617-b792-a43af5fdca0c)

Once you have done this, it is easier to configure the interfaces from the pfsense web utility.

![image](https://github.com/user-attachments/assets/32ca8f56-ee90-4504-b667-ddeaf4d2e353)

![image](https://github.com/user-attachments/assets/0e55da57-e368-420f-bf03-3d3cf081da79)

don't forget to save and apply!

You should now be able to see the interfaces on the CLI

![image](https://github.com/user-attachments/assets/b4cca66f-059a-4cc5-9be3-b0b294a28a61)

# 2. Clone Rocky Template to 2 new servers: web01-yourname and web02-yourname

We will operate using vsphere now. Create a new Rocky8 server (web1-jake) by cloning from the template we made in an earlier lab

You can set interface using specifications

![image](https://github.com/user-attachments/assets/09534fc3-16e8-486d-99e4-263053a0d88a)

don't forget to put it on the dmz

![image](https://github.com/user-attachments/assets/4e291b66-3d2e-4491-8b30-1b394c9e5ecd)

spin it up, quick ping to gateway

![image](https://github.com/user-attachments/assets/240aea09-c10a-4d5c-a372-e5f9ade0b8bc)

whipping up a quick apache server

![image](https://github.com/user-attachments/assets/fed84da1-ee32-4843-938c-6591ed7e0c88)

![image](https://github.com/user-attachments/assets/1cc77384-8adc-4656-b408-922565f53e3d)

We will create a second server web2-jake by cloning the first one since its already mostly set up.

![image](https://github.com/user-attachments/assets/1a8208de-7a20-4ce6-9224-9277e7e11db0)

This stuff needs to be different

![image](https://github.com/user-attachments/assets/f1729c8c-95fc-45b8-ae13-7293daaf18a5)

start up the machine and make sure its functioning like the other one

![image](https://github.com/user-attachments/assets/1a664944-8bdf-40c8-b21e-08cfb385e7d9)

we need to make a quick modification to index.html

![image](https://github.com/user-attachments/assets/29482db3-d93e-4eef-a479-699e5032aed3)

# 3. Clone Ubuntu Template for 2 new servers: Backup01-yourname and Monitor01-yourname

My template was too big so I had to make a new smaller Ubuntu VM (backup) and clone it to make monitor. But we can still use the specification created in the previous lab

![image](https://github.com/user-attachments/assets/7f1e8900-733c-4abc-9d86-58bd283096d6)

![image](https://github.com/user-attachments/assets/f74ea7a6-b987-4841-981f-df9c20e41ab6)

basic setup...

![image](https://github.com/user-attachments/assets/7c7d9970-828d-45e0-93f4-493ab5fbbfae)

![image](https://github.com/user-attachments/assets/4e5d7f7a-2163-4669-8f94-e4efe307b726)

![image](https://github.com/user-attachments/assets/3cb872df-114a-4643-819c-bcc228205ca5)

Some quick tests

![image](https://github.com/user-attachments/assets/727cd0d8-fda0-480a-b727-7849c10f97e2)

Now we can save this setup as a template

![image](https://github.com/user-attachments/assets/b31a5907-67e6-4d57-8a08-55e86615034f)

and we will make monitor1-jake from this template plus the specification

![image](https://github.com/user-attachments/assets/2d734615-c6f7-49e0-b192-5a5a22f1dfbd)

![image](https://github.com/user-attachments/assets/d84e8d3d-3415-44ba-a802-ed6b2d684bee)

![image](https://github.com/user-attachments/assets/b618a40d-c722-4eb4-a923-8bc352a531db)

We will need to set static IPv4 for this VM manually because it was originally intended to be used with DHCP. Not a big deal.

![image](https://github.com/user-attachments/assets/abf90df4-251e-4d48-8a15-0b98c672e398)

Running some tests

![image](https://github.com/user-attachments/assets/44d5bbbf-a5c2-4935-b1c0-5b2bef00fe80)

# 4. Configure Firewall settings

Both DMZ and MGMT have been given internet access as part of setup

![image](https://github.com/user-attachments/assets/f7a62631-9605-453e-877f-368e9114b12e)

![image](https://github.com/user-attachments/assets/6100da43-3c1d-4a4c-9fb4-97821ab87007)

But we will try instead to professionalize these rules into a fully realized policy

LAN Rules

![image](https://github.com/user-attachments/assets/139557c4-1d85-4778-af2c-15ca9e698126)

DMZ Rules

![image](https://github.com/user-attachments/assets/9b1654bd-e637-413a-98b9-75c4dde5177a)

MGMT Rules

![image](https://github.com/user-attachments/assets/5c8a1a10-8189-49ad-b7c7-035500d4fe5d)

# 5. Users/Roles

We do this mostly on DC1-jake

create webdev and sysadmin groups

![image](https://github.com/user-attachments/assets/eb35b009-f2a8-4eff-b8cb-124604be5d1e)

add two sample users to each

![image](https://github.com/user-attachments/assets/0bf387a3-bebe-4641-8743-dbf03ebb59a8)

and add them to the corresponding groups

![image](https://github.com/user-attachments/assets/a350f728-e0d6-4917-ac64-63969b899bb0)

Back on vcenter...

make a webdev folder (contains web1 and web2)

and a sysadmin folder (contains backup1 and monitor1)

![image](https://github.com/user-attachments/assets/24eeda93-7823-46f8-b229-2645a2403996)

Add webdev AD group as Virtual Machine Power User to the webdev folder

![image](https://github.com/user-attachments/assets/455f4987-7283-441f-9a14-a308cd43bb88)

and sysadmin AD group as Virtual Machine Power User to both folders.

![image](https://github.com/user-attachments/assets/f473ead2-794d-4e9b-a263-797b80d67f12)

Now try logging in as webdev1 to see what is accessible

![image](https://github.com/user-attachments/assets/10625412-4078-4e66-93e7-b2da15d8b54d)

As expected, webdevs can only access the DMZ webservers

try again with sysadmin1

![image](https://github.com/user-attachments/assets/719c928d-e5ff-4899-91f7-e9df2ccfe0ea)

It is working as expected

# Reflection

The individual listed steps of this lab were all pretty straightforward and I didn't have much trouble with them because they were mostly things I've done before. However, I encountered two major problems that really slowed me down. While playing with my pyvmomi code over the weekend, I accidentally shut down all of my VMs at the  same time, including my vcenter host. After starting back up, it wasn't working right, and couldn't connect to any VMs. I did a number of things including manually restarting the vcenter services with ```service-control --start --all``` however some services remained down. I spent a long time on this and eventually restored full functionality to vcenter but it became very unreliable and everything would disconnect literally every few seconds, so simple actions like starting a new VM would take upwards of 30 minutes. Also, I ran into really bad issues with storage space. My ESXi host only has 1 disk and by now it was nearly full. Even after deleting some old stuff, I still didn't have enough space to deploy Ubuntu VMs from the template I had created. Because you can't shrink a template, I needed to make a new (smaller) Ubuntu template from scratch, which added a lot of time especially combined with the ultra-slow vcenter operations.
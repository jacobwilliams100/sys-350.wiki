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

My template was too big so I had to make a new smaller Ubuntu VM (backup) and clone it to make monitor. But we can still use the customization options created in the previous lab

![image](https://github.com/user-attachments/assets/7f1e8900-733c-4abc-9d86-58bd283096d6)

![image](https://github.com/user-attachments/assets/f74ea7a6-b987-4841-981f-df9c20e41ab6)

basic setup...

![image](https://github.com/user-attachments/assets/7c7d9970-828d-45e0-93f4-493ab5fbbfae)

![image](https://github.com/user-attachments/assets/4e5d7f7a-2163-4669-8f94-e4efe307b726)

![image](https://github.com/user-attachments/assets/3cb872df-114a-4643-819c-bcc228205ca5)

Some quick tests

![image](https://github.com/user-attachments/assets/727cd0d8-fda0-480a-b727-7849c10f97e2)

Now we convert it to template
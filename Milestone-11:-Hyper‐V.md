# Booting the ISO

Start by downloading ```en-us_windows_server_2019_x64_dvd_f9475476.iso``` from ```http://192.168.3.185/files/```

![{4A8EE90A-03BC-40AD-AD02-D830FBBA071F}](https://github.com/user-attachments/assets/262a04db-051f-419f-8f1f-00dfee3a0477)

And make a bootable USB stick of it using **Rufus**

These settings are fine:

![{9505708D-0DB4-4B90-9120-10A22B5B6963}](https://github.com/user-attachments/assets/74c5b3d5-3f56-478e-a0cd-8f318aed79b3)

Once its done, plug it into your SuperMicro and use IPMI to access iKVM to boot from the drive

![{D621C231-9743-4CB0-97D2-71FD29160F29}](https://github.com/user-attachments/assets/b54712db-e7a2-43bc-88cf-41f98893e382)

# Installing Server 2019

Initiate the Windows Server 2019 install, choose DataCenter (Desktop Experience)

![{2407F6D8-18C5-45EA-9FF0-44B1D1DB6F22}](https://github.com/user-attachments/assets/a04c7f19-5eaf-417a-a04e-36bc275db2e2)

Delete all pre-existing partitions on the drives screen

![{5405EBF3-A96B-4EE7-9DF1-56B5745FAF09}](https://github.com/user-attachments/assets/f81cdc7a-f1b4-42d0-a6b4-dfb727b7d34a)

May take a little while

![{552C6910-A0EE-4215-B75C-B905C62C2126}](https://github.com/user-attachments/assets/06044bbd-e827-4213-a7ca-c6153df14b51)

If your SuperMicro is still plugged in from the previous labs, only "Ethernet" should be connected & active

![{9D08B46B-1307-4E3B-9AAF-B4AB33D2D796}](https://github.com/user-attachments/assets/564cd3c3-bc1d-4cdd-b0b9-49d4e5f759e9)

Configuring Network settings with ```sconfig```

![{1B9F4D30-7B04-4E59-BC72-C9AFA3ACA397}](https://github.com/user-attachments/assets/7e0d6ed9-51ae-4b22-8c6c-e755675c51b5)

also, change the hostname to SUPER-## where ## is your SuperMicro number

### Installing Hyper-V

Once your installation is ready-to-go, open **Server Manager** and go to Manage->Add Roles and Features

Continue through defaults until you get to the **Server Roles** screen and check **Hyper-V** 

![{EC085856-3703-4B2B-A03E-F221B79FD731}](https://github.com/user-attachments/assets/18769fcc-7c00-4835-b541-17f30c957953)

Click "Add Features"

Next, Next, Next

~~Check to create a virtual switch for the one network adapter you should have~~ This should not actually be checked, this caused me problems later

![{D909EBDA-ACBA-4C41-AF18-50FB41CF4638}](https://github.com/user-attachments/assets/ac980a15-26a9-4d01-a905-cafccd6d95e8)

Ignore the Migration screen, Next

Leave the "Default Stores" how they are, Next

and check restart and "Install"

![{77E101F4-470D-44BA-8E6B-1C3F30647F69}](https://github.com/user-attachments/assets/e25c3bc3-d898-4c4e-939d-524705eccbd3)

It will restart during the install process, this is normal.

### Virtual Switches

When you get back in, open **Hyper-V Manager** in the start menu

Open "Virtual Switch Manager" on the right pane

![image](https://github.com/user-attachments/assets/0e2cd28a-486a-4549-9474-734093dac971)

~~Rename the existing Virtual Switch (created during Hyper-V setup) to "Hyper-V WAN"~~ Create a new virtual switch and assign it to ```Ethernet```'s hardware interface

![{2FD38C73-33DD-4C6D-AD60-C78F70E2D5A7}](https://github.com/user-attachments/assets/777b9ffc-7f24-47b1-9e09-2d9a723c4fc2)

EDIT: you must also uncheck "Allow Management operating system to share this network adapter"

![image](https://github.com/user-attachments/assets/05ea7203-2810-40bb-8edb-0747bf1a7d78)

And create a new one (internal switch) called "LAN-INTERNAL"

![{DB78D319-182C-43CA-A5BD-697953116209}](https://github.com/user-attachments/assets/a539bbb7-f27f-4bc2-bc93-6ef03800afc4)

And one more (internal switch) called "nat"

Now, go back to **Server Manager** and click **Local Server** in the left pane

![{054C341A-915A-481B-A947-2F75383A9CCB}](https://github.com/user-attachments/assets/f21bf6eb-3c08-4fca-8941-f912e70e3da2)

From here...

* Change the hostname to "Super-##" if you haven't yet

* Enable Remote Desktop

![{1464AC2F-47DF-4D9A-B3B4-8ADA607D8C51}](https://github.com/user-attachments/assets/0b3096da-ea02-4d71-b830-57c294a081d7)

Change nat's IP to static ```172.25.96.1```

![{8FC9FC49-1643-4FDB-887B-A6E50D50C5E2}](https://github.com/user-attachments/assets/56bddb03-7baf-48fa-b7f3-b0bf962aa3b3)

Your Local Server page should look something like this now:

## Deliverable 1.  Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/34db25aa-f3f6-4bf7-af2d-3b84c819cb60)

At the end, it looked like this

![image](https://github.com/user-attachments/assets/7428b0b3-401e-498f-9047-18a2f10d0049)

# Installing Windows Admin Center - ‘WAC’

(Also explored in [SEC-440 Lab - Windows Admin Center](https://github.com/jacobwilliams100/sec-440/wiki/Lab-%E2%80%90-Windows-Admin-Center))

First, download and install Google Chrome from ```192.168.3.185/files```

![{6B943AC3-9657-4FFC-8F29-56416E850CFA}](https://github.com/user-attachments/assets/e41cc0b0-6ec1-405e-91db-e29381a2847a)

Then use it to download Windows Admin Center from ```https://aka.ms/WACDownload```

![{DCACC42E-42DA-4331-94E6-9C8E62D23041}](https://github.com/user-attachments/assets/5fa2a33f-2419-4164-b723-0c6f72007db2)

run it to install WAC

![{471C147D-DBD1-4B07-9606-77CF0E30DF90}](https://github.com/user-attachments/assets/f3e26b21-f515-4cc5-aaa4-ba35a2820def)

Default settings are fine

![{CFE20E42-00D3-4A2A-8A56-566DE40547BB}](https://github.com/user-attachments/assets/b74d12af-7a1d-4638-9396-0ed9d56fc623)

Go to the provided IP in chrome and log in with the OS' admin credentials

![{EBB7FD27-DA6E-4091-BB71-059B91B27237}](https://github.com/user-attachments/assets/cc4fc372-9b15-4277-8378-6e599f3dddeb)

Install the **Virtual Machines and Switches** extension by going to Settings (wheel in upper right corner)->Gateway->Extensions->Available extensions (if you don't already have it installed, I did for some reason)

Once its installed, go back to the dashboard, click "Super-##" scroll down in the sidebar, and click "Virtual Machines" (at the bottom)

## Deliverable 2.  Provide a screenshot similar to the one below that illustrates that you have installed WAC and the extensions.

![image](https://github.com/user-attachments/assets/79b0be11-5d2a-4362-ad05-0eb12dd6f474)

# HyperV VMs

We will be creating a pfSense VM in Hyper-V

Download ```pfSense-CE-2.7.2-RELEASE-amd64.iso``` from ```192.168.3.185/files/```

![image](https://github.com/user-attachments/assets/f84993f1-8966-49c4-be37-6805460d1dd0)

Back in Hyper-V Manager, go to SUPER-##, Actions->New->Virtual Machine

![image](https://github.com/user-attachments/assets/a31739d6-0079-4026-a3ca-02241665da3d)

Default location is fine, name it "fw-super-19"

![{0F17FE23-4164-46B3-93CA-33B2CCD582AF}](https://github.com/user-attachments/assets/731d1979-0da2-4d31-bb19-f201e6d7a7a9)

Pick gen 2

![{C74F3A1C-3C42-4D50-8CAE-7AC662473EB2}](https://github.com/user-attachments/assets/2ff1c3d6-dc95-42a9-ac1c-c03102260668)

1GB RAM is fine

![{B370C799-43C7-4242-A17B-D6345044770F}](https://github.com/user-attachments/assets/2dd1b774-5f83-4878-aa7f-cdddb3f8a081)

Put it on Hyper-V WAN initially

![{88261119-613D-4824-8024-75C171DC1332}](https://github.com/user-attachments/assets/b891f823-0661-49c6-8dd9-9c4d1d728161)

30GB is good

![{00081FAA-900D-4FCB-B6E1-141A2B3F2A36}](https://github.com/user-attachments/assets/be9e2788-7960-4595-a993-1fcbfc5f13cf)

For operating system, choose the pfense iso we downloaded earlier

![image](https://github.com/user-attachments/assets/70f78278-43d6-43b3-9104-0d8e7eae2425)

Finish for now

![image](https://github.com/user-attachments/assets/f47616d4-9517-4325-8fd0-2b916417253b)

### Additional config 

Rclick fw-super-## and go to "settings"

Add Hardware, Network Adapter

![image](https://github.com/user-attachments/assets/41e5bff5-dab4-4bc9-9655-8bd135e9465d)

Put it on LAN-INTERNAL

![image](https://github.com/user-attachments/assets/bec89370-2cd3-4a1b-bdaf-f6f9d7a43a49)

Go to Security, uncheck "Enable Secure Boot"

![image](https://github.com/user-attachments/assets/987692ac-7010-461f-af66-f1962f2a7b3b)

## VM2- Windows 11

We will be creating a second VM, running Windows 11. Use Chrome to download ```	en-us_windows_11_consumer_editions_version_23h2_updated_oct_2024_x64_dvd_4728d672.iso``` from ```185.168.3.185/files/```

![image](https://github.com/user-attachments/assets/91c7c1a7-d495-47c1-a810-b90b4c98dba1)

Follow the previous steps to create a VM of it called "WinDev2022Eval"

Give it 4GB RAM

![image](https://github.com/user-attachments/assets/885810dc-6cd4-482c-af23-62d24f7c6672)

Only connect it to LAN-INTERNAL

![image](https://github.com/user-attachments/assets/a2cc7bd5-45c7-4c61-a262-558e479c19e9)

~80 GB should be fine

![image](https://github.com/user-attachments/assets/80b58232-8b22-4293-9964-89b4bbf063df)

Boot from the Windows from earlier

![image](https://github.com/user-attachments/assets/e196b507-ca27-4e45-9c77-afbc737ec707)

Configure 2 or more VCPUs

![image](https://github.com/user-attachments/assets/2dbfc0f8-3356-44ec-9069-e6a905d97fe6)

Disable Secure Boot, Enable Virtual TPM

![image](https://github.com/user-attachments/assets/82d3e60a-11a4-4a11-b423-63dd8882f9bd)

Should be ready to go

### Setting up PfSense

Go ahead and power on fw-super-## in WAC

Then connect to it

![image](https://github.com/user-attachments/assets/9221e5be-516d-415b-9422-f645c7413cee)

Go through the pfsense setup. Defaults are fine

![image](https://github.com/user-attachments/assets/14dee83d-dca4-4d0a-a66c-671f44e7e9d5)

may take some time.

Go ahead and **reboot** when finished

Now we can configure it, assign interfaces from spreadsheet; configure DHCP on the LAN side if you like. config screen should look like this

![image](https://github.com/user-attachments/assets/02cf8371-d695-41cf-9e9b-835df608c968)

EDIT: I decided to change the LAN subnet from 172.25.96.x to 10.0.17.x because I was having trouble with it and was trying to match my architecture from earlier labs.

```hn0``` should be WAN

```hn1``` should be LAN

Use your network assignment from the spreadsheet, your pf-350x eth0

### Setting up WinDev2022Eval

Power up and connect to the VM, go through normal Windows installation process, defaults are fine, Pick "Pro" 

![image](https://github.com/user-attachments/assets/089a34f8-de1e-4881-9133-86a5931a9fbd)

![image](https://github.com/user-attachments/assets/b9e1bae6-cec6-4ac8-9fc7-a4a1a077afc8)

Will take some time

![image](https://github.com/user-attachments/assets/59da71b3-7d8b-46e6-8b3a-bf4427f86651)

Once you get in, if it tells you to connect to a network, open a command prompt with Shift+F10 and enter the command ```OOBE\BYPASSNRO``` to skip it

https://www.reddit.com/r/Windows11/comments/updn79/apparently_theres_no_way_to_setup_a_new_windows/

If you configured the pfSesne firewall right, you should instantly be given an IP configuration on LAN-INTERNAL from DHCP. Otherwise, you will need to configure it manually

![image](https://github.com/user-attachments/assets/837099ee-9cc8-44e0-9ef8-1974be43d401)

## Deliverable 3.  Provide a screenshot that shows connectivity from INTERNAL->WAN->GOOGLE Similar to the one below.

![image](https://github.com/user-attachments/assets/89c60702-3042-40b8-a4a5-81ddb039b7ba)

## Reflection

It was certainly interesting to explore yet another virtualization platform. This one was probably the easiest to set up. The stability and end-user experience on Windows was better than VCenter and OpenStack (no surprise with it being a Microsoft product). It handled Linux (pfsense) without any major issues too. Generally, I prefer open-source software, but I was actually very impressed by how well it worked "out-of-the-box" and how intuitive it was to use (aside from networking, which I will get to later). I think sometimes Linux/Open-Source fans don't realize that, from most organizations' standpoint, it is very important that software is intuitive and works reliably without extensive configuration.

I ran into a few issues though. Initially, my Windows 11 VM would not install, which I found out was because I didn't have Virtual TPM Enabled (a requirement for Windows 11 installation). After installing Windows, it would not let me get to desktop without first setting up a network, which is what I was trying to troubleshoot. A quick google search helped me find the OOBE\BYPASSNRO command to bypass this screen. My last and most severe issue was getting my pfSense VM to communicate with WAN correctly. To fix it, I needed to disable "Allow Management operating system to share this network adapter" which was causing my host OS' connection to the WAN interfere with pfSense's connection to the WAN interface. After this one the two instances of "Hyper-V WAN" on my ESXi host dissapeared, then I reconfigured pfSense one more time and it was working properly. I think that network configuration could be a bit more intuitive on Hyper-V.
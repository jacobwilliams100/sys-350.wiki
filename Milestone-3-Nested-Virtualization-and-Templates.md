# Part 1: Nested Virtualization

## Adding DNS Records for nested1-3 to DC1

![{D1D31695-B156-4D08-ACEB-DD2776AAEBCD}](https://github.com/user-attachments/assets/770ceedf-f700-4af6-a481-1d7e218fc46c)

![{DE3858A2-6246-4F75-813D-FF0B05B67430}](https://github.com/user-attachments/assets/f6d88951-99ce-4441-a98a-2ecaecd1437c)

View the A records in PowerShell with ```Get-DnsServerResourceRecord -ZoneName yourname.local -RRType A```

![image](https://github.com/user-attachments/assets/ef110607-d032-468a-8646-17e632aedab3)

### ESXi Auto-Start

Under Virtual Machines (left sidebar) enable Autostart on each VM

Using the same menu, make sure they autostart in this order:
1. pf 
2. mgmt1 
3. ad
4. vCenter

![image](https://github.com/user-attachments/assets/395aff1c-a0a1-45d3-882a-b51c4439f8eb)

## ESXi Virtual Appliances

Go on mgmt1 and download ```Nested_ESXi8_0u3_Appliance_Template_v1_ova-dl.zip to the datastore``` from the class fileserver (http://192.168.3.132)

![{3F9BBE25-368B-4154-A41A-D8FE72F9C37C}](https://github.com/user-attachments/assets/e5be7c03-741b-4c02-a88d-a650fc5cab0a)

and unzip it

![{DEB6AD43-2F5B-40C0-A642-E8F203D8FAFB}](https://github.com/user-attachments/assets/1c722d84-8979-4e39-b1fb-91c8fcfa67cf)

Now deploy the OVF template to vcenter

![{1DF09A5D-F930-4A15-8923-A6B981F17EB8}](https://github.com/user-attachments/assets/54f693e6-25e6-4dcd-b9aa-8bac064ad974)

Under storage: make sure you select thin provision

![{2A72027C-0135-460B-9D2C-8C33A4AE48F0}](https://github.com/user-attachments/assets/cb6113ec-cc28-4067-a0f3-bf7adda45fd9)

Select 350-internal network and assign network settings

![{FBCF1A2C-B5E2-4042-85EC-3D3CFE91E569}](https://github.com/user-attachments/assets/c484d2ea-e54b-4a58-9d57-c9224cc6b760)

![{749529C2-DA2A-439C-ADF6-91CFAD900694}](https://github.com/user-attachments/assets/d874f2f8-984b-4196-a084-ff08f37aa512)

and repeat for nested2&3 !

![image](https://github.com/user-attachments/assets/bbd10732-eb5d-4d5d-a89d-9798237ce5e3)

### 350-internal adjustment on ESXi

Back on ESXi: Go to networking->350-internal->Edit Settings, turn Promiscuous mode and Fordged transmits to ```Accept```

![image](https://github.com/user-attachments/assets/62def1bc-8b51-48e6-b895-02b5b6606743)

### Back on vSphere...

Power on nested1-3

### Add to datacenter

Rclick sys-350->Add Host

Enter hostname set earlier

![image](https://github.com/user-attachments/assets/386e74ca-745e-41bb-95a4-9870e29f11ac)

creds entered earlier

![image](https://github.com/user-attachments/assets/45e2fcbd-ca5c-48be-9cf9-572fe3f53491)

eval license is fine for now

![image](https://github.com/user-attachments/assets/55b3e94c-5338-4653-8316-13e031166f40)

No need to turn lockdown on

![image](https://github.com/user-attachments/assets/5d07d0ce-aa3e-4fef-bea8-c8272cc3937e)

![image](https://github.com/user-attachments/assets/af6c9d69-021b-4de9-a907-847a900d3965)

Repeat for nested2&3

# Part 2: Templates

## Configure DHCP on 350-Internal

Can use AD or pfsense but I will use pfsense because I do not like working with AD.

![image](https://github.com/user-attachments/assets/d65457d3-7251-4d6d-ae44-f1833b8148e5)

![image](https://github.com/user-attachments/assets/7907db11-0ede-49fe-8125-390bf6c6912b)

## New VM for Templating

We will use ****lubuntu,**** another lightened version of Ubuntu

Downloading...

![image](https://github.com/user-attachments/assets/d25431ac-211d-4e55-9c30-f711604456dd)

Upload to datastore

![image](https://github.com/user-attachments/assets/e18f8589-dda6-4582-9592-96abdfbc0125)

Creating VM

![image](https://github.com/user-attachments/assets/ec7a599b-4fae-48b1-8257-1b235521fc3c)

![image](https://github.com/user-attachments/assets/7f9cb9bc-f0de-4a42-9033-9b359b9590db)

![image](https://github.com/user-attachments/assets/19c26558-65dc-4506-9952-e82b131d081c)

![image](https://github.com/user-attachments/assets/88f38487-0155-4525-94c5-1c8a5d6fdff3)

4GB ram, 60GB storage, connect to 350-internal and use lubuntu ISO as optical drive

![image](https://github.com/user-attachments/assets/46467560-48cd-444b-8801-f0f1be72ea32)

Power on, standard installation, make deployer user

![image](https://github.com/user-attachments/assets/385845b2-3c94-40fc-8391-69634390c9ba)

Once set up and logged in, see if you have DHCP address

![image](https://github.com/user-attachments/assets/f0930b89-ab09-4120-8fd6-7fbce3ca1060)

Install VMware Tools

![image](https://github.com/user-attachments/assets/1b61d35b-ab89-4699-9832-9619c64712c3)

Install Perl

![image](https://github.com/user-attachments/assets/c8b69ebd-df8f-4420-b2b0-a037433d2c6d)

and shut it down.

![image](https://github.com/user-attachments/assets/7ea30094-15b3-44ec-ab5b-969a0f5b27dd)

## Conversion of VM to a template

Rclick Ubuntu->Template->Convert to Template

![image](https://github.com/user-attachments/assets/2c38927f-4734-4353-a92c-0c7b1b1ae86c)

### Customization Specification

Go to left bar->Policies and Profiles->VM Customization Specifications and click "New"

![image](https://github.com/user-attachments/assets/f5fa1cca-c937-4132-8298-b2ce8e8ff623)

![image](https://github.com/user-attachments/assets/55ba8c0d-b759-4565-b329-86a0ee328082)

Now we will create a VM from this template.

Create a new VM, from template (select Ubuntu) and check "Customize the operating system"

![image](https://github.com/user-attachments/assets/c5365a44-2236-46a8-baa4-f536d1dbcb9c)

![image](https://github.com/user-attachments/assets/1b634ebb-f3ee-4560-88ee-76757f455c2a)

![image](https://github.com/user-attachments/assets/d6c9ffb4-33ee-4b69-b3ac-38c4fd78c93e)

Find the task in the task console by clicking "More Tasks" at the bottom of the screen.

![image](https://github.com/user-attachments/assets/0a1232db-8d52-4d69-9e92-88691275acae)

## Repeating the process with Rocky Linux

(mostly the same steps)

Download ISO

![image](https://github.com/user-attachments/assets/9740f99b-b910-40b1-97fc-846df211b060)

Upload ISO

![image](https://github.com/user-attachments/assets/21e68c66-976f-4726-804b-8708eac7c69a)

Create VM

![image](https://github.com/user-attachments/assets/533afd78-cfeb-49dd-b5fb-d35b25a57ab0)

Startup and go through installation, making "deployer use", installing vmware tools (don't forget to start + enable) and perl, testing DNS, then shut down.

![image](https://github.com/user-attachments/assets/8eb17702-3800-4c0e-8705-683d2f8654e7)

![image](https://github.com/user-attachments/assets/f2970bca-569c-4628-b672-f790f515f998)

![image](https://github.com/user-attachments/assets/b4135e71-87bc-4a85-82a3-bc747e53e6a7)

![image](https://github.com/user-attachments/assets/94cce75f-d132-4471-83f3-0c3696ce9419)

![image](https://github.com/user-attachments/assets/5bf88d2e-e38d-4df7-b249-f417b1668a7d)

![image](https://github.com/user-attachments/assets/53c87da3-f684-437c-94b9-90dc710de8b1)

Convert to Template

![image](https://github.com/user-attachments/assets/a390cd2a-fa36-47f5-bc10-3dcf8dc0ef5c)

Create specification "Rocky8Specification", turn on prompt user for IPV4

![image](https://github.com/user-attachments/assets/b3e60cc3-a423-460c-af59-8caab378cd2f)

Make new Rocky VM Rock-01-jake from Template and Specification

Custom hostname + IPV4 address

![image](https://github.com/user-attachments/assets/f1ad2a69-961c-4527-a6b9-58396b1fa60c)

Clone successful

![image](https://github.com/user-attachments/assets/9587be5c-95be-4743-95f0-c5a2631352a2)

![image](https://github.com/user-attachments/assets/8bbc2470-81c7-4761-8b53-1c0c655dd265)

# Deliverables

## Deliverable 1: Provide a screenshot showing the A records for nested 1-3
![image](https://github.com/user-attachments/assets/05e4e24c-c041-41d6-9918-94d5afa1de52)

## Deliverable 2: Provide a screenshot that shows your 4 hypervisors
![image](https://github.com/user-attachments/assets/0bc68538-6198-4cbf-83c1-3063ce3e9574)

## Deliverable 3: Find the Cloning Task in the vCenter Task Console and provide a screenshot.
![image](https://github.com/user-attachments/assets/c6e963ce-de7e-4c22-a109-795cd38a3eee)

## Deliverable 4: Create another VM and Custom specification for Rocky 8.  Deploy the template with a custom IP address.  Provide a screenshot of both the cloning task as seen in Deliverable 3.  As well as a screenshot of the VMs powered on IP address that should match the one entered during New VM Creation.

![image](https://github.com/user-attachments/assets/b26fcc00-084e-453a-9bc2-dee8dc6871f0)
![image](https://github.com/user-attachments/assets/a27b4146-d079-4fca-a4e6-9fa861a4dc43)
![image](https://github.com/user-attachments/assets/07286200-b572-4876-907c-29b341675c4d)

# Reflection

This lab was actually pretty painless. The stable foundation I built over the last two labs made this pretty simple and straightforward. The instructions were detailed and very easy to follow with minimal troubleshooting and outside research. I had to look up just a few things, like finding out how to access certain functions of vSphere. I ran into some minor issues with DHCP on pfSense but it was simply because I forgot to save my configuration. I also ran into some unexpected trouble with the very last step. My Rocky VM was not deploying properly from the template. It took me a while to figure out that I didn't start and enable vmware tools before making the template. So I just remade the template from scratch with a fresh Rocky VM. I feel confident going into the next lab.
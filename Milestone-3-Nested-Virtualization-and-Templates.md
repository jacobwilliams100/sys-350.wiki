#Part 1: Nested Virtualization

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
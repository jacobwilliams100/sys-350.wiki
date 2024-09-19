# VM Setup

Add WinServer 2019 iso to the isos folder on your datastore. It will be located on the Cyber Share X Drive.

![image](https://github.com/user-attachments/assets/f849d673-3726-4881-9d3d-1bfa6ce967ae)

Create a VM from the new iso

![image](https://github.com/user-attachments/assets/d5eae0db-82aa-4fa9-9061-13a710e1b4d9)

- 8GB RAM

- 2 CPUs

- 80GB storage (thin)

![image](https://github.com/user-attachments/assets/6c445b70-7817-4771-9ae4-e80599060e64)

Don't forget to add the iso as disk drive

![image](https://github.com/user-attachments/assets/c92a7624-e4ca-4846-a420-79f5f3c35f25)

Run the installation normally

make sure to select standard, desktop experience

![image](https://github.com/user-attachments/assets/139c5913-d437-4a94-88b9-b5e375cdf38f)

Download updates

![image](https://github.com/user-attachments/assets/73310403-a3ae-43db-b6d4-fa8293fcd2bc)

![image](https://github.com/user-attachments/assets/826108bd-cb26-448e-8451-2e0689f6a243)


### Installing SSH

```wget https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1```

```Unblock-File .\windows-prep.ps1```

```.\windows-prep.ps1```

### Install VMWare Tools

![image](https://github.com/user-attachments/assets/813d5967-f93e-40a1-989f-4e42415dc7a7)

![image](https://github.com/user-attachments/assets/db972a62-9fd2-4ef3-b823-ab085a51aee4)

Once you do this, turn the system off and change the network adapter to 350-internal, and start back up

![image](https://github.com/user-attachments/assets/ffc905a2-3f01-495e-ba26-29070855095b)

Take a new snapshot called "Base"

![image](https://github.com/user-attachments/assets/b36959d4-ba37-4c03-b76f-20c5c0b6f5f5)

IP settings:

![image](https://github.com/user-attachments/assets/c4b17c1c-1af3-4612-a695-3db00f31d932)

Setting hostname:

![image](https://github.com/user-attachments/assets/83d831eb-41de-4f7b-9ebe-0f19999cdb72)

Installing Active Directory and setting up forest:

![image](https://github.com/user-attachments/assets/045796fe-9bb4-4bd5-90e0-d19bb23aedec)

New Named Domain Admin

![image](https://github.com/user-attachments/assets/8392890f-2dfb-479d-85c3-a97b360b2816)

DNS

Setting up records

![image](https://github.com/user-attachments/assets/c9f03d22-856f-45a6-8277-d72b50c6fd23)

Deliverable 1: Testing from mgmt1

![image](https://github.com/user-attachments/assets/a281018f-13de-46fd-b387-b85ebd63741d)

Success!

# VCenter Installation

Change mgmt1's DNS to 10.0.17.4 (DC1)

Add search domain too.

![image](https://github.com/user-attachments/assets/9db4abe8-8f6e-4cb6-a332-7eab9f36e1bf)

And add a DN

Mount the VSCA ISO as MGMT1's optical drive

![image](https://github.com/user-attachments/assets/46c33608-89cc-4d14-865b-9ee20f32ac20)

Navigate to and run the installer

![image](https://github.com/user-attachments/assets/add13b98-6d98-46d6-9e81-ecd8489385cb)

![image](https://github.com/user-attachments/assets/c617afbc-36a2-47a4-8630-4ee0de270eb3)

![image](https://github.com/user-attachments/assets/a40bebfc-c2d1-4712-9876-a748797dffac)

![image](https://github.com/user-attachments/assets/3b9a00bc-6554-4d87-ac77-e71a554d3b84)

![image](https://github.com/user-attachments/assets/47394ee8-2827-499a-bd82-b572df6fa8a5)

IMPORTANT: Enable Thin Disk Mode

![image](https://github.com/user-attachments/assets/ec928620-b84f-408f-b385-2ca5b63e6552)

IP Settings:

![image](https://github.com/user-attachments/assets/b9ef6797-9d9c-49ca-ab53-1c7e8e51005d)

Let it load. will take some time.

![image](https://github.com/user-attachments/assets/03dd6d89-8c8d-428b-bf62-c9fde9a77e53)

![image](https://github.com/user-attachments/assets/31aee1aa-21ca-4be4-b711-11b355606416)

Once again, it will take some loading.

![image](https://github.com/user-attachments/assets/1d5b2376-c28d-4840-a0a9-0f8a3c9c1c18)

![image](https://github.com/user-attachments/assets/7efd2c10-7241-458c-9126-57d6ffdb07d5)

After logging in, create new data center

![image](https://github.com/user-attachments/assets/6b1ff4d1-a119-4717-801a-2eefb72b1dbc)

Now add a host to the datacenter

![image](https://github.com/user-attachments/assets/38add464-f628-43ee-a8ab-7df0f6f541ae)

![image](https://github.com/user-attachments/assets/2d1f86bc-8926-41f3-8204-1671c6eb1c43)

![image](https://github.com/user-attachments/assets/b8183453-e645-43cb-ac56-7f1f3a61ae96)

Wait for it to turn on and the list will populate

![image](https://github.com/user-attachments/assets/faa75bef-dca8-4873-a60d-6214e50d3a32)

### Licensing

![image](https://github.com/user-attachments/assets/788f7b64-a132-4f2c-a30d-2e08b8d00752)

![image](https://github.com/user-attachments/assets/0cde9fa0-0107-46de-b00b-bae357cd22a7)

# SSO Integration

We are going to join the AD Domain

![image](https://github.com/user-attachments/assets/8ac39e4d-7673-4b08-b877-a4240ce8945f)

Note: I had a LOT of difficulty with this stage. If you get errors...

-Make sure the timing is synced up on DC, EXSI, and vcenter

-Add a DNS Record to vcenter

![image](https://github.com/user-attachments/assets/f9a1a90b-dfb2-49c9-997e-08676ebeb408)

![image](https://github.com/user-attachments/assets/a67a51fa-8070-41fe-8f36-45cedc2145e4)

![image](https://github.com/user-attachments/assets/81b4df2c-a369-4972-bf81-0656a7e04812)

Now reboot vcenter

![image](https://github.com/user-attachments/assets/8512186d-95d8-4baa-88af-2babc33e7eab)

It will be inaccessible for a bit

![image](https://github.com/user-attachments/assets/58ff7198-d968-4a97-bb5c-2b4fe8d18060)

Add Domain Admins from the AD Domain as Administrators

![image](https://github.com/user-attachments/assets/3d169683-7e3c-44ac-a267-63cb413c8d54)

You should now be able to log in as named domain admin.

![image](https://github.com/user-attachments/assets/74f88455-cbcd-4f07-b7de-ba20509bf5f3)

# Deliverables

## Deliverable 1: SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With your session show the logged in user, their primary ad groups, and the A records for your primary zone
![image](https://github.com/user-attachments/assets/c3f5691d-41f7-416e-9c97-560959b0e4a9)

## Deliverable 2: Provide Screenshots that show:

### Your current vCenter version
![image](https://github.com/user-attachments/assets/a542a257-f0da-4f7a-bf7b-777a17160c62)

### Valid vCenter license (have not been provided licenses yet.)
![image](https://github.com/user-attachments/assets/a13a5e9d-38c8-4f0f-9e9c-6b8d796dee64)

### Valid vsphere license
![image](https://github.com/user-attachments/assets/e5e294df-4c59-4192-bf7f-41d26f5ec5ee)

## Deliverable 3: Provide a screenshot showing your named domain administrator login in the upper right of the vCenter UI.

![image](https://github.com/user-attachments/assets/fc59c627-bdc6-443d-b87f-6bafde89da36)

# Reflection
This lab was a real challenge. A misconfiguration of my DNS kept causing me issues with vcenter and I eventually just had to rewrite all of my DNS record, and wipe and reinstall vcenter. DNS and Active Directory are already things I tend to have trouble with, but it was ultimately a learning experience. I also had a really hard time joining vcenter to the AD Domain. Getting their clocks to sync up was a real challenge. Even after getting the clocks fully sync'ed, for some reason it still would not join. The only way I could solve it in the end was by adding a DNS suffix to vcenter remotely. But in the end, I got everything working properly which is what matters.
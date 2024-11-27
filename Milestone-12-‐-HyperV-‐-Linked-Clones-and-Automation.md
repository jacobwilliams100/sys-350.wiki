# Parent Disk

Start by downloading ```ubuntu-24.04.1-desktop-amd64.iso``` from ```192.168.3.185/files/```

![{411871B7-A7A1-4195-9034-042F699AB8DF}](https://github.com/user-attachments/assets/bdd6e484-6b09-4ffd-ae4e-626899661df2)

Now in **Hyper-V Manager,** create a **New Virtual Machine**

Name it "Ubuntu24-base"

![{9904112C-60B7-4666-AEAE-E40B6A8B16A3}](https://github.com/user-attachments/assets/985b3322-d064-4838-b584-30c66af12b81)

Pick "Generation 2"

![{C2C02888-629B-4A06-9293-444F0DA75962}](https://github.com/user-attachments/assets/2ef5c95f-8b29-40ec-bec3-6b0d0956883f)

Bump it up to 4GB RAM

![{2D65077C-93B9-413B-940A-FF9C468C43F6}](https://github.com/user-attachments/assets/f152daa2-cd74-494b-b3f7-37a6a250841e)

Put it on ```HYPER-V WAN```

![{9127EC04-8A5C-4DA9-A78C-AE87FBB9D763}](https://github.com/user-attachments/assets/a6cdbd56-57af-49a2-9320-61497a94b6d3)

20GB is enough storage

![{0EAC5D23-FDA1-4943-B0CE-F3598230F689}](https://github.com/user-attachments/assets/f6accf2c-33cc-494e-a0f8-8c5ca670d286)

Make sure to set the the installer to the iso we downloaded a second ago

![{37DCABDF-F099-4640-8C92-790F715B1A7B}](https://github.com/user-attachments/assets/948c4c4d-fc05-4cc3-8fe8-8d6a6c2343ed)

Then in settings, make sure to disable Secure Boot, and Add another vCPU while you're at it

![{5AE03EFD-74C5-4D8A-A9AB-AA17832A71ED}](https://github.com/user-attachments/assets/ee368fb6-8aae-4fce-9491-8e41743cbbba)

Turn on, and go ahead with the initial setup

![{26EC16C4-0CFF-4CC8-82E2-CDAC8399EDD4}](https://github.com/user-attachments/assets/7dc870fb-5443-4e09-b236-8ebb300930a9)

![{9020AA07-228D-4363-9D7C-200374029EEE}](https://github.com/user-attachments/assets/c467f0bc-18e9-4a89-9a09-a631cc57ccc7)

When it wraps up, go ahead and restart

![{DA0EEB87-9CF1-4478-BF15-AB3401CFA931}](https://github.com/user-attachments/assets/efb7b899-39d7-4a9b-8e04-e4cbff4cf426)

When its back up, download the baseline script from https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh and run it

![image](https://github.com/user-attachments/assets/e6de20e9-5de8-4464-b2c9-e554bf64c96e)

![image](https://github.com/user-attachments/assets/c6820e64-f219-4cd0-9b12-f2f29be99f5c)

I decided to install a couple more programs just for variety:

* Audacity

* VLC Media Player

* GIMP 

![image](https://github.com/user-attachments/assets/29c79542-3658-4255-bc9d-8a5405957ff5)

![image](https://github.com/user-attachments/assets/fc5c9dc2-7aec-4e7c-86a7-d229ae189f31)

![image](https://github.com/user-attachments/assets/ba7ef3c3-a6c7-4d42-88d0-3c723489f1d9)

![image](https://github.com/user-attachments/assets/2617309b-77f0-40bf-b049-8ae6dae4c181)

And we will also create a folder "test" on desktop before powering off

![image](https://github.com/user-attachments/assets/d94f7c39-5e79-46ca-b7c3-a6ec65f280ef)

![image](https://github.com/user-attachments/assets/ddcec7c3-d17c-4140-99b8-2e2c01acccf6)

Try taking a snapshot

![image](https://github.com/user-attachments/assets/6802d9e1-6a8a-433f-8d9a-13d8ecf0bae5)

## Deliverable 1.  Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions. Provide a screenshot similar to the one below.

In my case, **Ubuntu24-base.vhdx** was located at **C:\Users\Public\Documents\Hyper-V\Virtual hard disks**

![image](https://github.com/user-attachments/assets/b531bad7-3aeb-4d8b-8575-c814fb7a1c5f)

Read-Only is important for this Disk to make sure it remains static. The plan isn't to actually use Ubuntu24-base, but to use it as a basis for **Linked Clones** to save on space. Because of this, the base really should not change.

# Child Disk

Back in **Hyper-V Manager** deselect **Ubuntu24-base** and Go to **Actions->Hard Disk...**

![image](https://github.com/user-attachments/assets/38d5ac53-d3ab-4ec1-9e25-b6f89eee0399)

VHDX is fine

![image](https://github.com/user-attachments/assets/dd97fae1-a013-4b8b-a0f1-4f6a3afb4316)

IMPORTANT: Select **Differencing**

![image](https://github.com/user-attachments/assets/0b32e118-2de1-4fe7-a4fb-afc1bf51f106)

Name it "sonofubuntu", default location is fine

![image](https://github.com/user-attachments/assets/8b9b0740-3cdb-487e-9999-95e8fcf07432)

And select **Ubuntu24-base.vhdx** as the **Parent Disk**

![image](https://github.com/user-attachments/assets/166e6d6d-f09e-4c44-aff9-b13bd34d526c)

It should look like this.

![image](https://github.com/user-attachments/assets/62015250-a25c-4c5b-a2c7-5eb8662f9d4b)

Now we will create a new VM with the same specs as Ubuntu24-base, but using **sonofubuntu.vhdx** as its storage

![image](https://github.com/user-attachments/assets/106fd128-82ef-4264-957a-ed0f6bbef3b4)

![image](https://github.com/user-attachments/assets/f1962530-2616-47d0-ae95-488204ba73e9)

![image](https://github.com/user-attachments/assets/312877aa-4803-4e20-89d1-ba30f941a81c)

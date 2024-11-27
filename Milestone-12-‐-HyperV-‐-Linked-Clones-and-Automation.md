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

## Deliverable 1.  Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions. Provide a screenshot.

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

You should now be able to boot into sonofubuntu, and log in with the same credentials as the base image. It has the same software we installed earlier.

![image](https://github.com/user-attachments/assets/fed16709-7bf3-42ed-822b-761ec85a39ec)

Go ahead and make a very simple change, like drawing a picture and saving it to desktop

![image](https://github.com/user-attachments/assets/92652ed9-a470-45ab-b1d1-c94cca067b24)

## Deliverable 2. Provide a screenshot that shows ‘sonofubuntu’ running as well as the very tiny difference in disk attributes.

![image](https://github.com/user-attachments/assets/0ae12580-7b5d-45e3-8930-6c2c2e3e7abc)

# Automation

We will be automating Hyper-V with **Powershell**

## Deliverable 3.  stop sonofubuntu

```Stop-VM -Name "sonofubuntu" -Force```

![image](https://github.com/user-attachments/assets/02c66fb5-8b75-4c84-802f-8623cf99e981)

![image](https://github.com/user-attachments/assets/dab8a140-9309-4221-b818-252613381919)

## Deliverable 4. take a checkpoint of sonofubuntu called snapshot1

```Checkpoint-VM -Name "sonofubuntu" -SnapshotName "snapshot1"```

![image](https://github.com/user-attachments/assets/4003ed98-6a05-472a-a325-87d37374e5d8)

![image](https://github.com/user-attachments/assets/73356fa7-d1e0-489d-930c-7a0a6744857c)

## Deliverable 5.  start sonofubuntu

```Start-VM -Name "sonofubuntu"```

![image](https://github.com/user-attachments/assets/0facfda6-125c-4c41-81a7-90df1e8bdd47)

## Deliverable 6.  switch sonofubuntu to another network

**sonofubuntu** must be off first.

To move **sonofubuntu** to **LAN-INTERNAL**:

```Set-VMNetworkAdapter -VMName "sonofubuntu" -Name "Network Adapter" -SwitchName "LAN-INTERNAL"```

Then use ```Get-VMNetworkAdapter -VMName "sonofubuntu"``` to see if it changed

![image](https://github.com/user-attachments/assets/da28bee4-6d58-49e5-96f1-2efd9bbfb166)

As we can see in the Settings, **sonofubuntu** is now on **LAN-INTERNAL**

![image](https://github.com/user-attachments/assets/b3568953-5511-436a-ac67-4a6d31a7681b)

## Deliverable 7.  Create a new Base VM using an OS that is not Ubuntu.
Research & write a script to automate the creation of a Linked Clone of your new OS base image using Powershell. Provide a screenshot of your successful script/command(s) and a screenshot of your running OS and the virtual properties of your child disk.

I have decided to create a **Manjaro** VM

![image](https://github.com/user-attachments/assets/0bc8512f-6e3a-42e4-9f44-0327379cf6a8)

![image](https://github.com/user-attachments/assets/914c91b6-f98e-46da-a5ef-54496e895572)

Prepping install for Hyper-V

![image](https://github.com/user-attachments/assets/fd3b5cb8-3821-46a5-8867-3cfdc6a87453)

Once this is done, shut down.

With the assistance of ChatGPT, I automated the process of creating a **Linked Clone** of **Manjaro-base.vhdx** called **sonofmanjaro.vhdx** using the Powershell script **LinkedClone.ps1**

https://github.com/jacobwilliams100/sys-350/blob/main/LinkedClone.ps1

```
# Drafted using ChatGPT

# Asks user to specify parent filepath and child filepath,
# Sets parent filepath to "read only"
# Creates a linked clone at the child filepath using the parent filepath as parent
# Then creates a new VM using the child filepath as storage, effectively creating a cloned VM

# Getting information from user
$ParentPath = Read-Host "Enter the full path to the parent .vhdx file"
$ChildPath = Read-Host "Enter the full path to the child .vhdx file"
$VMName = Read-Host "Enter the name for the cloned VM"

# Check if ParentPath exists
if (-Not (Test-Path -Path $ParentPath)) {
	Write-Error "Parent VHDX file not found at $ParentPath"
	exit
}

# Set parent disk to read-only if it isn't yet
try {
	$ParentFile = Get-Item -Path $ParentPath
	Set-ItemProperty -Path $ParentFile.FullName -Name IsReadOnly -Value $true
	Write-Host "Parent VHDX file has been set to read-only."
} catch {
	Write-Error: "Failed to set the parent VHDX file to read only: $_"
	exit
}

# create a differencing disk (linked clone)
try {
	New-VHD -Path $ChildPath -ParentPath $ParentPath -Differencing
	Write-Host "Linked clone created successfully at $ChildPath"
} catch {
	Write-Error "Failed to create linked clone: $_"
}

# create a new VM using new differencing disk
try {
	# 4GB RAM, 2VCPU, Gen 2, Secure Boot Off, Hyper-V WAN Network, linked clone as storage
	$VM = New-VM -Name $VMName -MemoryStartupBytes 4GB -Generation 2 
	Add-VMHardDiskDrive -VMName $VMName -Path $ChildPath
	Set-VMProcessor -VMName $VMName -Count 2
	Set-VMFirmware -VMName $VMName -EnableSecureBoot Off
	Add-VMNetworkAdapter -VMName $VMName -SwitchName "Hyper-V WAN"
	Write-Host "Virtual Machine '$VMName' created using '$ChildPath' as storage."
} catch {
	Write-Error "Failed to create or configure the VM: $_"
}
```

![image](https://github.com/user-attachments/assets/1057c005-21d2-4602-be92-3f066e53dbc5)

It sets the **Parent Disk** to **Read-Only**

![image](https://github.com/user-attachments/assets/6f464daf-2fea-41a8-bb0d-cc87b597b74c)

It creates a **Linked Clone** of the **Parent Disk** (notice the small file size)

![image](https://github.com/user-attachments/assets/cb7d9fcf-5307-48c2-bc45-d17517beb622)

And it creates a VM, with the correct specs, and using **sonofmanjaro.vhdx** as storage. So when it is turned on and accessed, it will appear identical to **Manjaro-base** which is the VHDX it was linked from.

![image](https://github.com/user-attachments/assets/673e3f6b-441a-4b5d-9d7a-2ce40ae9d80a)

# Reflection

I really enjoyed this lab. It was a bit more difficult than I expected, but still much easier than the PyVmomi labs for VMWare. One of the nice things about Windows is the software integration; Powershell communicates with Hyper-V seamlessly without having to import a bunch of Python dependencies. The hardest part was looking up which commands to use, which was not even that hard. The script processing was very responsive and gave quite useful feedback when something failed. I was also a bit suprised by how well Hyper-V handled a non-Debian Linux distribution like Majaro. I didn't run into any serious issues with installing or running it. After doing these labs, I'm suprised Hyper-V isn't actually more popular, as it "just works" (and a lot better than my experience with VMWare for sure). I suspect it might not scale as well as VMWare or may not work as well for larger, distributed virtualization applications. For example, I did not notice any way to manage multiple bare-metal servers like you can with hosts on VCenter.
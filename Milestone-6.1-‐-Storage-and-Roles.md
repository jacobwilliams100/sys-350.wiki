# Part 1: Storage with NFS

Creating new datastore

![image](https://github.com/user-attachments/assets/5652da06-cf11-4819-82b4-8f83c59b1137)

Select NFS

![image](https://github.com/user-attachments/assets/ae0d30e7-c0ad-438d-bfbc-84a5c3801fbc)

We want 4.1

![image](https://github.com/user-attachments/assets/c881f83d-5596-41dd-984e-6740cd72c63c)

NFS name: Super#-NFS-Shared

NFS Folder: /var/nfs/share

NFS Server: 192.168.3.190

![image](https://github.com/user-attachments/assets/f183ae07-35e0-489b-b2cd-965795e9dba6)

No Kerberos

![image](https://github.com/user-attachments/assets/1249dac5-cf44-40da-9ebb-e7cdef770576)

select this host

![image](https://github.com/user-attachments/assets/de3ac537-38e8-4af3-9db8-44542dbdd43d)

and Create!

![image](https://github.com/user-attachments/assets/7ad64027-75cc-4094-af4a-70ae25e2c1b2)

## Deliverable 1.  Provide a screenshot that shows the NFS properties of your NFS share.

![image](https://github.com/user-attachments/assets/7345b535-7ce5-4fd0-83d4-a1d16ad9c0d1)

Making a sample file superX.txt

![image](https://github.com/user-attachments/assets/789af3c5-1d47-48ae-9d4a-2092742dd863)

and upload it to the NFS Share! (Note, it may may fail and direct you to accept a certificate. If so, do it!)

![image](https://github.com/user-attachments/assets/fc83a20d-f9a6-4123-bf37-db0ffd204e03)

## Deliverable 2.  Provide a screenshot that shows the uploaded file in your NFS share.

![image](https://github.com/user-attachments/assets/c95c3370-94cb-4a3d-ab15-164de623b939)

## Task 2: Another NFS Datastore for VMs

Create a new datastore...

![image](https://github.com/user-attachments/assets/33629d3f-6aa1-4b75-a755-6f298cd18127)

NFS, NFS4.1,

these settings

![image](https://github.com/user-attachments/assets/75906f5f-3d3e-4b5f-9986-31db308905c7)

no kerberos

put it on super19 only

![image](https://github.com/user-attachments/assets/0875de92-889f-473b-bf20-9fdefeeeabcb)

![image](https://github.com/user-attachments/assets/3d8f3dbd-8153-40a8-8f91-83578d5b94e7)

## Deliverable 3 Take a screenshot showing the second NFS Datastore

![image](https://github.com/user-attachments/assets/1f074097-5bb8-4ac8-8266-1f828de89e5d)

Launching new VM from Rocky8 Template

![image](https://github.com/user-attachments/assets/46cc2cc8-098a-4dc2-b873-24ffcee8350d)

![image](https://github.com/user-attachments/assets/da16d6f5-73ec-40ad-a4e4-21924465598e)

![image](https://github.com/user-attachments/assets/c616fbe7-cdfb-4377-8b87-bae6489deaa0)

![image](https://github.com/user-attachments/assets/60ae7a17-b7b4-4d23-8070-76d78e1e0358)

Pick SuperX-NFS-VMs and MAKE SURE TO SELECT THIN PROVISION

![image](https://github.com/user-attachments/assets/96108003-c6fe-444d-8c40-4fea5cce4d87)

![image](https://github.com/user-attachments/assets/78888ae7-e79f-48d9-ab3d-cd1d658d4e85)

## Deliverable 3.5: Take a screenshot of your new VM

![image](https://github.com/user-attachments/assets/acf4bc25-c4f3-4742-9240-9fb39b41f5ef)

# Part 2: Roles

On the second tab, add a folder "rbac"

![image](https://github.com/user-attachments/assets/f116cd32-8e99-4474-bbcd-290046855b9d)

and create three subfolders "alice" "bob" "charlie" and "shared-vms"

![image](https://github.com/user-attachments/assets/9108e470-8e7a-42d3-9abd-ebd862370466)

Creating AD Users for Alice/Bob/Charlie in Active Directory Users and Computer on DC1

![image](https://github.com/user-attachments/assets/6998f9b2-4ede-4bda-b129-c59fe82e6b4c)

Make sure to uncheck the change password requirement

![image](https://github.com/user-attachments/assets/2df4deb2-f146-473d-b692-06568e4b5a3f)

Create two groups:

* sys350-power-user (includes alice)
* sys350-restricted-user (contains bob and charlie)

![image](https://github.com/user-attachments/assets/c26c8795-cb7b-466a-8fac-857e8d646056)

Back in vSphere, rclick the alice folder, add permissions, and add these permissions

![image](https://github.com/user-attachments/assets/6f35433e-0ddb-4a4b-b400-17b9e2985d13)

let's throw the VM from earlier in the Alice folder

![image](https://github.com/user-attachments/assets/5d828d05-0aeb-4c7e-9581-73643fa75cf2)

log back in as alice@jake.local

![image](https://github.com/user-attachments/assets/4ecd0dca-c229-4a36-b218-d60121318311)

notice, we can only access the resources in the alice folder we created earlier.

## Deliverable 4: Login as alice and demonstrate you are limited to the VM placed in the alice folder.  Provide a screenshot

![image](https://github.com/user-attachments/assets/791bcd08-7c92-473b-8609-e08876113d9c)

Now, back on the domain admin vsphere, we will whip up a new VM in the shared-VMs folder and add some new permissions

![image](https://github.com/user-attachments/assets/026111af-a09c-4b54-ab0c-db63dde4380c)

![image](https://github.com/user-attachments/assets/c93ccc67-31a5-4bb6-8bb4-ffc319b6a7de)

Bob and Charlie should be limited to a handful of console operations.  For instance Bob should not be able to Grab a snapshot. Relog as Bob and try it.

![image](https://github.com/user-attachments/assets/0c0b417e-de84-441b-92f9-77fbcb2a7cb4)

## Deliverable 5.  Provide a screenshot demonstrating that Bob's Take snapshot option is grayed out.

![image](https://github.com/user-attachments/assets/49c15cf9-f95e-415d-9133-4a44fa26a9e0)

Ok, we've decided that the ‘Virtual Machine’ console user role has far too much power. Figure out how to clone the role, name it something like "Virtual Machine console no power user". Edit this cloned role such that those assigned that role will not be able to perform power operations. Change the permissions for share-vms so that the restricted user group gets your new limited role. 

From the administration section, clone this role

![image](https://github.com/user-attachments/assets/18d25eba-a1df-4196-b5c3-1a788fa42ac6)

![image](https://github.com/user-attachments/assets/0c18d1e2-8d72-4fee-8f1d-2fe3497dce86)

Now edit it

![image](https://github.com/user-attachments/assets/1e19a0d5-42ad-4eaf-9b6b-aba1ada8425a)

![image](https://github.com/user-attachments/assets/f6585706-98b5-436f-bb61-a57af44b84c6)

uncheck power off, power on, reset and suspend

![image](https://github.com/user-attachments/assets/1ad4b0dd-950c-4d78-ab2e-cccda3df1f30)

![image](https://github.com/user-attachments/assets/fdb4043f-72dd-4c1f-998f-b1d9ed3cb0c1)

back on inventory, change the restricted-user group to utilize this new role

![image](https://github.com/user-attachments/assets/3c6ab384-e27c-4cc7-aa50-ddf639422365)

![image](https://github.com/user-attachments/assets/496a4445-1b90-49e3-b6ae-a140b7aa2ee4)

Now, relog as charlie, and see if you can power off the VM you have access to

![image](https://github.com/user-attachments/assets/563ddbbe-1917-476b-8f9f-283b5c12004c)

# Deliverable 6: Provide a screenshot of Charlie's VM with the PowerOn, Off actions disabled.

![image](https://github.com/user-attachments/assets/71e1430e-424c-4618-a94b-49de80e5ac9f)

## Deliverable 8: Reflection

This lab was relatively simple and straightforward. The biggest difficulties came from navigating vSphere to set things up correctly, but this just took some browsing and exploring the different sections of the UI. Also, it took me a while to get started because I was dealing with an unrelated storage issue that was making my management VM VERY slow. I had worked with NFS a bit before in SYS-265, but it was interesting to see how virtual environments could interface with them.

NFS has no security by default, and the administrator must implement security by whitelisting specific IP Addresses and hostnames. However, this can be circumvented, if an attacker hijacks the NFS server's DNS, allowing the assignment of legitimate hostnames to unauthorized IPs. NFS 3.x is especially vulnerable because it does not actually enforce any file locks; unauthorized clients can still modify/delete locked files. Similarly, data in-transit to and from NFS 3 is transmitted in clear text, meaning sensitive data could be intercepted and read without decryption.

https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/s1-nfs-security#s3-nfs-security-hosts-nonnfsv4

https://community.netapp.com/t5/Tech-ONTAP-Blogs/NFSv3-and-NFSv4-What-s-the-difference/ba-p/441316
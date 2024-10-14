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

# Task 2: Another NFS Datastore for VMs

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

### Part 2: Roles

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

# Task 1: Prepare USB Installer

![image](https://github.com/user-attachments/assets/b480d359-6670-44df-801a-fd6ad4a9baa6)

Get xubuntu iso from the X drive, Rufus default settings but set the Cluster size to 16kn

![image](https://github.com/user-attachments/assets/9081b294-f2bd-4d9f-8b9d-4bf5f0a68f3f)

# Task 2: Prepare Super for installation

get into IPMI using address from spreadsheet

![{B95F5B40-F769-4FE3-8CA5-72D36D94DEE3}](https://github.com/user-attachments/assets/9b6c3e92-9175-45e2-8a4b-aa282207b2a4)

Connect USB to super

![image](https://github.com/user-attachments/assets/29770250-e679-437a-904a-439eb00e05c6)

enter iKVM

![{38C135AB-E4A6-4872-8175-6D2692D5D6EE}](https://github.com/user-attachments/assets/654cc041-001b-408a-834c-7861b81847eb)

# Task 3: Install Xubuntu on Super

Reboot Super and use f11->boot menu, boot from UDISK (USB)

NOTE: at this point I could not get Super19 to recognize the USB. I troubleshooted this for a while and the solution that worked was using a newer version of Xubuntu (24.04.1) so I repeated the above steps with that OS to get to this point.

![{0B84902C-8497-460F-AD1B-7283A709DE47}](https://github.com/user-attachments/assets/01e379ba-2b79-4ee9-9f9f-c6ae5d53d9d3)

![{7ED0B06C-8768-47AB-A527-1CB3BEF52A11}](https://github.com/user-attachments/assets/04e841f5-0401-4662-abd4-f902a645082c)

Run through installation process

no internet

![{65651513-F701-4592-9BAE-2106AFAD5DC0}](https://github.com/user-attachments/assets/f9326c5a-47b4-4197-a8e2-b3733d16e3e5)

We will be wiping the disk

![{875C4086-7B7B-4B5D-A5A8-2069E1258756}](https://github.com/user-attachments/assets/ed196843-3bb1-4f32-bf29-c44f210fc892)

![{056BC672-13BB-4CD5-AF8B-59C952D7C213}](https://github.com/user-attachments/assets/cf67279a-ddb0-4dd5-9181-201ffbd2f5a7)

May take some time...

![{D64F081B-5953-4FCE-97D0-A926DBF43E74}](https://github.com/user-attachments/assets/b9990008-fed2-4927-a555-d18fe0312b7b)

when it finishes, go ahead and restart (don't forget to remove USB)

When it turns back on, configure the network assignment.

Get the information from the assignment spreadsheet.

![{C613CD72-54C7-47F2-B672-2AE66694ECEF}](https://github.com/user-attachments/assets/86de6235-2643-4a33-8e7d-e65b98a6bcc2)

ping to gateway, internet

![{A9EC158F-75D9-431C-A56E-DC57C496F096}](https://github.com/user-attachments/assets/900d9a35-0a0d-4da0-8078-06b47ae9a97b)

NOTE: At this point I had extreme difficulty getting chrome remote desktop to work in ubuntu, so I went back and tried the old ubuntu version (22.04) and miraculously it worked this time, so I repeated all of the above steps for the new installation.

Installing Chrome Remote Desktop

![{C4AA8E52-FE43-4896-9B77-9E8EFFF63041}](https://github.com/user-attachments/assets/fbef0965-dca9-474e-baf3-ba75db84b6ee)

![image](https://github.com/user-attachments/assets/9df3e13d-5268-4857-a823-7cff9adb5999)

## Deliverable 1.  Provide a Screenshot that Shows the CRD Banner and the running version of xubuntu

![image](https://github.com/user-attachments/assets/ee485dfa-31dc-424a-bdbc-4a1537c08686)

# Task 4: Install OpenStack

Install Microstack (beta channel) with ```sudo snap install microstack --devmode --beta```

![image](https://github.com/user-attachments/assets/9d669cd0-6ff4-4b24-82e8-53262bfa3b21)

finished!

![image](https://github.com/user-attachments/assets/80605032-9ebd-46f0-a226-41c81ee8c8a6)

initialize with ```sudo microstack init --auto --control```

![image](https://github.com/user-attachments/assets/e1ed9b3d-8ffb-488a-8d4e-35f0f07ea788)

(may take a while)

![image](https://github.com/user-attachments/assets/249b3f21-50e3-4503-a747-74e3b0405942)

Access OpenStack via web browser to ```http://10.20.20.1/```

![image](https://github.com/user-attachments/assets/4602a1cf-8136-4347-9bef-c39eafb45ae4)

Find the password with ```sudo snap get microstack config.credentials.keystone-password```

![image](https://github.com/user-attachments/assets/79817eea-5ae0-429a-acee-e1687d28340a)

Logging in

![image](https://github.com/user-attachments/assets/f580a751-3130-4870-88f9-ea0aa514b302)

Landing page

![image](https://github.com/user-attachments/assets/4ea2ee50-5d76-4214-a4e0-590925bf9ff1)

Go to computer->images to see the CirrOS image made during the build

![image](https://github.com/user-attachments/assets/1e7fcf78-0e12-43b3-b9ae-abc724f244db)

![image](https://github.com/user-attachments/assets/859bd6f3-2414-439d-a5f7-b3f8ed5431e7)

Launch your first OpenStack instance (VM) called “test” based on that CirrOS image with ```microstack launch cirros --name test```

![image](https://github.com/user-attachments/assets/1f7af41d-ed03-4084-bd2c-0eb9aca5ca5a)

SSH into this new insance with the provided command ```ssh -i /home/jake/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.175```

(default password is ```gocubsgo```)

once in, try running a command!

![image](https://github.com/user-attachments/assets/0e9f0b1f-cd58-41ad-93bd-6600a47b1aa1)

You can also access test through the web UI by going to ```Instances```

![image](https://github.com/user-attachments/assets/eff6144f-c452-4ffb-be8d-0ad7140f6af9)

## Deliverable 2.  Provide screenshots that shows your running OpenStack Dashboard that includes your running instance and has identifying information about your group!

![image](https://github.com/user-attachments/assets/5e6135a4-409d-4234-8bb7-4bac51e1caad)

## Deliverable 3.  Tech Journal - Basic Documentation - Make sure to clearly document your Basic OpenStack Server Network Information and the commands that you used to install OpenStack.

You are reading it.

# Reflection

Oddly, the most challenging part of this for me was getting Chrome Remote Desktop running properly. I tried so many different ways of installing it natively and could never get the config screen to come up, so instead I installed it via SSH which eventually worked. From there, everything was relatively easy. Microstack/Openstack seems like an intuitive, stable, and lightweight virtualization platform and I am looking forward to learning how to do more things with it.
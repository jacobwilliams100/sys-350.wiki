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

Installing Chrome Remote Desktop

![{C4AA8E52-FE43-4896-9B77-9E8EFFF63041}](https://github.com/user-attachments/assets/fbef0965-dca9-474e-baf3-ba75db84b6ee)

## Booting the ISO

Start by downloading ```en-us_windows_server_2019_x64_dvd_f9475476.iso``` from ```http://192.168.3.185/files/```

![{4A8EE90A-03BC-40AD-AD02-D830FBBA071F}](https://github.com/user-attachments/assets/262a04db-051f-419f-8f1f-00dfee3a0477)

And make a bootable USB stick of it using **Rufus**

These settings are fine:

![{9505708D-0DB4-4B90-9120-10A22B5B6963}](https://github.com/user-attachments/assets/74c5b3d5-3f56-478e-a0cd-8f318aed79b3)

Once its done, plug it into your SuperMicro and use IPMI to access iKVM to boot from the drive

![{D621C231-9743-4CB0-97D2-71FD29160F29}](https://github.com/user-attachments/assets/b54712db-e7a2-43bc-88cf-41f98893e382)

Initiate the Windows Server 2019 install, choose DataCenter (Desktop Experience)

![{2407F6D8-18C5-45EA-9FF0-44B1D1DB6F22}](https://github.com/user-attachments/assets/a04c7f19-5eaf-417a-a04e-36bc275db2e2)

Delete all pre-existing partitions on the drives screen

![{5405EBF3-A96B-4EE7-9DF1-56B5745FAF09}](https://github.com/user-attachments/assets/f81cdc7a-f1b4-42d0-a6b4-dfb727b7d34a)

May take a little while

![{552C6910-A0EE-4215-B75C-B905C62C2126}](https://github.com/user-attachments/assets/06044bbd-e827-4213-a7ca-c6153df14b51)

Configuring Network settings with ```sconfig```

![{1B9F4D30-7B04-4E59-BC72-C9AFA3ACA397}](https://github.com/user-attachments/assets/7e0d6ed9-51ae-4b22-8c6c-e755675c51b5)


# Deleting Drive Partitions

Creating GParted USB using Rufus

![PXL_20241211_145033268](https://github.com/user-attachments/assets/b8b92057-8812-4343-8f85-452e2be5d5ae)

![{97280A6A-84D5-4182-8EF2-B422ED8F8480}](https://github.com/user-attachments/assets/0b415ffd-2085-45b4-8d32-1a02f7ead202)

Plug it in

![PXL_20241211_145850673](https://github.com/user-attachments/assets/a0c96522-f158-4b4a-b7bf-e177e6f2b0d2)

Log into SuperMicro, restart it

![{3A0C2985-A787-4496-93D6-36CA864A3DD0}](https://github.com/user-attachments/assets/9c72ab75-27bd-4918-bb3e-1de4bf7bd560)

When you get to this screen, mash F11

![{988D55C4-8CDF-4739-B7E8-A9130552B8E3}](https://github.com/user-attachments/assets/d3bfad7f-68e4-4568-bc3b-2129c62e2409)

At the boot menu, select the UEFI USB

![{81743C70-1A76-45FF-847E-BF4DA9F5E40F}](https://github.com/user-attachments/assets/04b72064-2c8e-466e-b06e-4c92d8097ade)

At the GNU GRUB screen, select the default option - **GParted Live (Default Settings)**

![{78448F1C-8C8E-4390-BD41-13B88C9C263C}](https://github.com/user-attachments/assets/d63ef979-9e17-495b-9d9a-28b64b9cf3f2)

Select default - **Don't touch keymap**

![{CF2DD8B1-D157-4471-A0EB-3490DD7494FF}](https://github.com/user-attachments/assets/34cf1034-0b22-4af0-9465-9eab449fbc1c)

Just hit enter for both of these selections to choose the defaults

![{69057886-E63C-48E5-85F6-077F83388321}](https://github.com/user-attachments/assets/6280281e-4769-4c1c-a1cf-3e2df7314d3f)

Wait a few minutes, and you should get to a screen like this showing all of your device's paritions

![{195F6FB7-6574-418C-A8DA-517BCBC3EE9D}](https://github.com/user-attachments/assets/8256ec95-718b-435e-8aea-f94c4e7719d8)

Go ahead and delete all the partitions in **sda** with **Rclick->Delete** until there is only **unallocated** left

![{985CBF71-26A0-4760-82B4-8EAF7F236972}](https://github.com/user-attachments/assets/0042ae55-4c1b-4b1e-987e-25f47677b39c)

You will need to repeat this for all onboard service devices. Make sure you **do not erase the partitions from your USB disk beccause it will make GParted crash**. In my case, there was only one onboard storage device, sda (sdb was my USB drive)

![{72609CCA-A7D3-4EAC-878B-23E601FF39DA}](https://github.com/user-attachments/assets/d4fcb25c-e7a7-4899-a05c-5af961b58506)

Once all the partitions are gone, click the **green check mark** and then **apply** to start the wipe

![{87676F1F-11F4-46A2-BB45-8AE87E980BB1}](https://github.com/user-attachments/assets/875f3fb5-24ec-417f-80a5-5b28680abe97)

After completion, it should look something like this:

![{4D83C81C-6F84-419F-B67A-D4662FFCE1B0}](https://github.com/user-attachments/assets/5d7ea6f6-1bff-4315-b07d-cd7cc48311c3)

After this, you may restart the SuperMicro, but don't forget to remove the USB. When finished, it should boot into a screen like this:

![{F5EB0FFA-0CE3-4EDB-BD87-3D4DE255CF12}](https://github.com/user-attachments/assets/8d2550f8-03ee-4105-b9e4-0441525ab128)

## Deliverable 1. Submit a screenshot only unallocated space in the partition table. 

![image](https://github.com/user-attachments/assets/f34ef2b1-5d90-42a4-8945-03dbdf4bd243)

![image](https://github.com/user-attachments/assets/df34edbc-18cd-4807-9e9d-e5ba87e07f49)

(I only have 1 drive)

## Reflection

This lab was very simple and straightforward, just wiping everything and preparing the server to be used by the next class. I had never actually used the standalone version of GParted before, so that experience was interesting and valuable. A long time ago, my father and I would use something called MiniTool to delete partitions and clear data on old computers. I enjoyed this class a lot, learning about some different virtualization platforms. I am looking forward to applying what I have learned to my homelab environment, which currently only uses physical computers.
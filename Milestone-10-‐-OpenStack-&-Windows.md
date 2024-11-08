Builds off lab 8

# Prerequisites

We must Enable IP Forwarding

use ```sysctl -w net.ipv4.ip_forward=1```

![{0976931E-B89B-461C-8527-D93275F29656}](https://github.com/user-attachments/assets/843b8919-1b6e-4ee3-be5f-f71ce32aa50c)

Update the settings so it persists after a reboot, do ```nano /etc/sysctl.conf```

and uncomment this line:

![image](https://github.com/user-attachments/assets/b1b4d702-30ec-496f-8ec4-132d5f570155)

## Dependencies and KVM

We must install KVM-based VM manager. Start by upgrading packages with ```sudo apt upgrade```

![{DAF6460A-42A5-4EE9-B9E5-E35B37430AD0}](https://github.com/user-attachments/assets/c72a2a8b-8e8a-46a1-aaa9-dedb7698e80c)

Then run these commands to install dependencies:

```sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager```

```sudo systemctl is-active libvirtd```

![{A4DFFF95-6766-4D16-8430-851E2B97E1F7}](https://github.com/user-attachments/assets/259e92fc-6661-47b3-9d57-7d4c4de9a2e4)

![{27C3E19A-1323-4670-A123-F9665FCBD2CC}](https://github.com/user-attachments/assets/b3eda7af-e324-475c-9d92-815efc00a49d)

![{58CA16AA-04A7-4C9F-AC9B-AD69F889F747}](https://github.com/user-attachments/assets/a4b2ceec-2419-4507-a7be-09b4511aa2f2)

Add your user to the libvirt group with ```sudo usermod -aG libvirt jake```

![{BDF2DFF4-278B-4153-AC53-12742C57E46A}](https://github.com/user-attachments/assets/6eb9152c-f441-4333-8f58-b1de014b4937)

You will need to relog to activate the permissions.

Open the KVM Virtual Machine Manager with ```sudo virt-manager```

![{4025928C-FE83-4F5C-A647-DEBCBDBCD71D}](https://github.com/user-attachments/assets/c9112a9c-676a-4f5f-a512-53f3cdaca05c)

## Deliverable 1. Provide a screenshot showing your running KVM. Show it with some proof you are on your super.

![{CEDCC6C0-BE22-4B7C-B293-A902D08C4F21}](https://github.com/user-attachments/assets/2b152fba-84cb-4abd-9a06-225b815f92ab)

# Image Creation

## Downloading Necessary Files

Go to ```https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso and download``` ```virtio-win-0.1.262.iso```

![{B3A85BAD-A9C6-4E05-A28A-5091B96D36EA}](https://github.com/user-attachments/assets/c18a10e3-dea7-4fe1-9d43-b50a3d7fbbcf)

Then go to ```http://192.168.3.185/files``` and download ```en-us_windows_server_2019_x64_dvd_f9475476.iso```

![image](https://github.com/user-attachments/assets/3e460057-5dd1-4264-b6e7-7a9c6c2caa3f)

Move both files from ```/home/jake/Downlaods``` to ```/var/lib/libvirt/images/``` (necessary for permission reasons)

![{58BC3227-1B4C-4E50-A4A3-AF1EE7D62521}](https://github.com/user-attachments/assets/3b938bbc-2812-49e1-81fa-e28de6cf112b)

## Building the Base Image

Back in virt-manager, Click "Create New Virtual Machine"

![{E1C9F62D-920F-4499-9590-C06D030F12FE}](https://github.com/user-attachments/assets/41aa88bc-6428-4a22-930e-ca3488ef4ee6)

choose local install media, and pick /var/lib/libvirt/images/en-us_windows_server_2019_x64_dvd_f9475476.iso

![{A0A1B927-AEA2-409E-85F0-5B6ADB9DF0A3}](https://github.com/user-attachments/assets/7763419c-0cab-46bc-a755-9264219015bc)

Bump up the RAM to 4096

![{69A18F7F-7E4F-4ED7-9BE3-57DDEC9B6D2C}](https://github.com/user-attachments/assets/f9c1f06a-1794-4ab4-8543-4cf7f18d1987)

Pick "Select or create Custom Storage" and Manage

![{E332339E-56CC-48BB-BAC6-EA237C0C6FD3}](https://github.com/user-attachments/assets/1856128d-2bf4-4d4f-8725-5249a8b571f6)

![image](https://github.com/user-attachments/assets/f29b9f27-1724-46c3-9dff-ec5da3c964e4)

Then create a new volume

![image](https://github.com/user-attachments/assets/60813b1a-8905-48ea-99c5-5099135e8289)

"raw" format, 25GB

![image](https://github.com/user-attachments/assets/e9f38ca0-116c-4479-adca-2e740bc90037)




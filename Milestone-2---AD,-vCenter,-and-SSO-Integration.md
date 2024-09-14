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

![image](https://github.com/user-attachments/assets/c617afbc-36a2-47a4-8630-4ee0de270eb3)

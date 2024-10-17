## Setting up pyvmomi and VSC

```sudo apt update```

```sudo apt install python3-pip```

```pip3 install wheel```

```pip3 install pyvmomi```

```pip3 install pyvim```

for vscode...

```sudo snap install code --classic```

and git...

```sudo apt install git```

## Cloning git Repo

Open Visual Studio Code from the (not) start menu

![{4330243D-0623-4347-8CC0-6A86BA280B1E}](https://github.com/user-attachments/assets/67f77f95-537a-4744-9b88-8fb7ce1e30dd)

go to this icon-> clone repo (must have Git installed)

![{A686BE48-218B-4D4B-B317-7041C4E0F859}](https://github.com/user-attachments/assets/4eb21df3-c668-47c6-aca9-ecdff3384cf0)

and sign in to your account, select desired repo

![{76772FFE-3DA1-43C6-886B-96AC11A1C52C}](https://github.com/user-attachments/assets/cf1bec4d-74ac-46da-89b5-89a7b09d08da)

# Deliverable 1.  Figure out how to clone your course git repository.

![image](https://github.com/user-attachments/assets/afb2e1ee-70de-4730-adbf-f22453a4ce14)

# Deliverable 2. Demo  your own interactive session with vcenter via pyvmomi.

![image](https://github.com/user-attachments/assets/886b4dbb-8741-4aec-9144-833c0a93c1b4) 

## Writing the program with Python

code may be found in this repo:

https://github.com/jacobwilliams100/sys-350/blob/main/project4point1.py

## Enabling VMWare Tools on pfsense

Will need to do this to get the program to work properly with fw01

![image](https://github.com/user-attachments/assets/103ca710-acb7-4e38-9edf-0fe49043914b)

![image](https://github.com/user-attachments/assets/c95732bf-f6ab-4e51-bc64-00c8f14003d0)

https://www.youtube.com/watch?v=j4XmKvVtDUA

# Deliverable 3. Provide a link to a short video showing program requirements and explaining the code.

https://drive.google.com/file/d/1Zm2qDoHBs13H0sy30Ji0fa4bZ3ToJwvf/view?usp=sharing

# Deliverable 4: Tech Journaling

You are viewing it right now.

# Deliverable 5. Reflection

I had a ton of difficulty with this lab, mostly because I had barely touched Python before this lab (and haven't done much programming at all in years because I fundamentally do not enjoy coding). I did not even understand how to use VSCode with GitHub; I was so confused that I couldn't get my code to sync with my repo. After watching some videos, I learned how to stage, push, pull, sync, etc. As for the program itself, I had to watch some videos and use ChatGPT learn about methods, if-then-else statements, and especially the more specific functions for interfacing with vcenter. My major hangups included figuring out how to get python to import data from a json file (I needed a dependency to make it work), the VM search/selection function, and getting it to only return details from the one selected. I kept running into an issue where option 3 would return the details (or rejection message ) for every VM no matter what, and it turned out to be because I added an extra tab to the else statement. Unlike some other languages, indentation is VERY important in Python.

Not a programming issue, but I ran into difficulty getting open-vm-tools installed on pfsense fw01, but eventually figured it out with the help of a video.

From doing this project, I learned that Python is a versatile language and there are often very many ways to perform a function. I certainly improved my skills a bit too. I think that I definitely could have made my program shorter, cleaner and more efficient, but it already took me a while to get it all working correctly and I was afraid of breaking something.
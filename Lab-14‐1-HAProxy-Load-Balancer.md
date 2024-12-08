# I. Lab Set-Up

## A. Configure 2 Web Servers in VMWare

Download the VMs for HAProxy and CentOS Web Server

![image](https://github.com/user-attachments/assets/30eb183a-9939-4e9e-9f3a-de2c5cd1c1f2)

Extract the Apache-Base VM, renaming the folder "Server 1"

![image](https://github.com/user-attachments/assets/9575a262-72eb-4831-9315-9122b74b56d6)

Open the VM in VMWare

![image](https://github.com/user-attachments/assets/bf6e238e-da16-4d2c-a65f-be38976b9431)

Rclick->Rename Server 1

![image](https://github.com/user-attachments/assets/449a5b35-10b0-4f3a-af3a-34a0617f9c6c)

Now extract the Apache-Base VM again, renaming the folder "Server 2"

![image](https://github.com/user-attachments/assets/91a9212e-887d-4f25-b815-cc3303c3ba88)

Like server 1, open it in VMWare and rename it Server 2

Make sure they are in Bridged Mode, start up both, log in with credentials from the assignment, grab IP addresses with ```dhclient``` and make sure they can ```ping``` each other

![image](https://github.com/user-attachments/assets/64462810-6157-41a2-8394-c6f334e6a2d8)

![image](https://github.com/user-attachments/assets/cc6cd81e-302f-4a2a-bee0-179dcc4d1953)

On both servers, create a very simple web page at ```/var/www/html/index.html``` that indicates the server's name

![image](https://github.com/user-attachments/assets/1a5e13f1-303f-4ab8-be2c-5dbf3cae0119)

Now on both servers, start Apache with ```systemctl start httpd```

![image](https://github.com/user-attachments/assets/e40f3808-c722-4386-8cd2-2b3697a20fcc)

From your workstation browser, verify that you can reach the website on both server IP addresses before proceeding

![image](https://github.com/user-attachments/assets/8cbfdb26-4ec8-4c06-956f-67aed3d63b98)

## B. HAProxy Server 

Extract the HAPROXY VM, rename the folder, open it in VMWare, log in, grab IP address, and make sure you can ping Server 1 and Server 2

![image](https://github.com/user-attachments/assets/847338cb-eafe-467f-850c-f33763807d50)

![image](https://github.com/user-attachments/assets/1b383ec9-1cb8-4c90-80ea-8ba2fb7d902a)

![image](https://github.com/user-attachments/assets/312d5c0f-6675-4631-8e30-d8b9878bff06)

# II. Configuring Load Balancing in HAProxy

## A & B, Define the "Frontend" and Define the Backend

On HAProxy, edit ```/etc/haproxy/haproxy.cfg``` and add these lines:

![image](https://github.com/user-attachments/assets/c1a82af2-3b56-4a97-9b27-c3e041c97c29)

save and quit, then restart haproxy with ```systemctl restart haproxy```

![image](https://github.com/user-attachments/assets/5cd8862f-c80f-49cf-8ac9-a357b467fcbb)

## C. Testing HAProxy

From your workstation, browse to the HAProxy IP address. You should see either the Server1 or Server2 web page. Try refreshing a few times, it should cycle between Server 1 and Server 2!

## D. Submit screenshots of the Server 1 and Server 2 pages displayed in a browser with the HAProxy IP address

![image](https://github.com/user-attachments/assets/b80a2c4b-1073-4aab-9d1a-a71d1a2a6efb)

![image](https://github.com/user-attachments/assets/b1c44727-a336-4acd-bc63-fb6353ddc138)

# III. Enable HAProxy Logging

On HAProxy, edit ```/etc/rsystlog.conf```

modify these lines to look like this:

![image](https://github.com/user-attachments/assets/7c10151f-9207-474f-a202-c262b5cc34a9)

and these:

![image](https://github.com/user-attachments/assets/cecf3f51-abdb-4e5c-9a5b-238b677a187e)

save, quit, and restart rsyslog with ```systemctl restart rsyslog```

Create haproxy.log with ```touch /var/log/haproxy.log```

Then start a capture with ```tail -f /var/log/haproxy.log```

Go back to the haproxy IP in your web browser and refresh a few times. You should see the connections being logged

![image](https://github.com/user-attachments/assets/bcc5e326-49f5-43cd-ad58-69095804e4e6)


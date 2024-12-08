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

![image](https://github.com/user-attachments/assets/bcc5e326-49f5-43cd-ad58-69095804e4e6)

Create haproxy.log with ```touch /var/log/haproxy.log```

Then start a capture with ```tail -f /var/log/haproxy.log```

Go back to the haproxy IP in your web browser and refresh a few times. You should see the connections being logged

![image](https://github.com/user-attachments/assets/83080d50-a17c-4779-a455-65aa626f7d2c)

## D. Submit screenshot of haproxy log showing roundrobin connection attempts

![image](https://github.com/user-attachments/assets/dfe2a447-674b-4afc-9aee-e0e9bc0adeb4)

# IV. Configure Health Checks

Edit ```/etc/haproxy/haproxy.cfg``` again and change the backend lines like this:

![image](https://github.com/user-attachments/assets/41272a58-2ff2-4829-9efc-1469a5c39e5b)

save, quit, restart haproxy

Now do ```Run a tail -f /var/log/haproxy.log```

![image](https://github.com/user-attachments/assets/98994828-efc1-4d83-92db-64b95d18794d)

Then shut down Server 2

On the log, you should get a "server2 is DOWN" message

![image](https://github.com/user-attachments/assets/3d25672a-cac3-40c7-ad73-b75b003e3935)

If you try to connect to the frontend IP, you should only see the Server 1 page no matter how many times you refresh

![image](https://github.com/user-attachments/assets/a3b68464-6cc2-4211-b662-ca9e250f95d4)

Now turn Server2 back on, and run ```dhclient``` to get the IP address back, then restart httpd

![image](https://github.com/user-attachments/assets/aead11e3-f41d-4c34-929c-a03996c8a45d)

Back on the log, you should now see a "server2 is UP" message!

![image](https://github.com/user-attachments/assets/b2f22c58-4c50-40eb-a013-eaabaf10afb7)

Now, try this again, but instead of shutting down Server 2, just stop HTTPD with ```systemctl stop httpd```

Similarly, you will get a "server2 is DOWN" message

![image](https://github.com/user-attachments/assets/3175adb6-4615-4f49-a1a9-efad2278fd7d)

start HTTPD back up, and you will get a new "UP" message

![image](https://github.com/user-attachments/assets/1e751f2c-efe2-4831-8c6d-c482a8c2ac25)

## D. Submit screenshots of the haproxy.log showing server 2 going down and up again

![image](https://github.com/user-attachments/assets/b5bf8295-07eb-4e5f-8faf-cbc3deeec1e1)

# V. Additional HAProxy Configurations

## 1. Many backend servers do not use standard ports so change the web server Apache listening ports on server1 and server2 from 80 to 8008 

On server 1 and 2, edit ```/etc/httpd/conf/httpd.conf``` and change this line to ```8008```

![image](https://github.com/user-attachments/assets/f4f41c1d-1a75-4424-9274-fa8aa8407be4)

save and quit

Now on HAProxy, modify HAProxy.conf to change the ports for the backend servers to ```8008```

![image](https://github.com/user-attachments/assets/fdd1b36c-ee55-4e09-bf56-dcde1ae436dd)

and restart haproxy

Open port 8008 with ```firewall-cmd --zone=public --add-port=8008/tcp --permanent```

![image](https://github.com/user-attachments/assets/e90688b7-7480-450f-bac4-2e6c74ec3fd8)

Go ahead and restart httpd on both now.

You should now be able to navigate to the servers individually (by putting :8008 on the end of their IP) or through the HAProxy IP (normally, on port 80)

## Submit: screenshots of:

* server listening on port 8008

![image](https://github.com/user-attachments/assets/5ac51455-4ead-4113-90ae-7418c4342a5c)

* HAProxy balancing correctly (browsed to Frontend IP)

![image](https://github.com/user-attachments/assets/e443f411-10cf-47bf-9398-e7719bf02a43)

## 2. Update the HTTP Checks to look for specific URL 

Edit haproxy.cfg again, and add this line:

![image](https://github.com/user-attachments/assets/533cfeb4-2498-4282-ba9b-9aaec5086c4f)

save and quit, restart haproxy

start logging again with ```tail -f /var/log/haproxy.log```

and then on Server 1, rename ```index.html``` to ```index1.html```

![image](https://github.com/user-attachments/assets/6124b2de-25b2-4ea1-99db-08ffcea07d2e)

The log on HAProxy will show a "server1 is DOWN" error, stating a Layer7 error

![image](https://github.com/user-attachments/assets/b35de125-9456-4ddc-8e84-56b8c1e84868)

Back on Server 1, rename ```index1.html``` back to ```index.html```

![image](https://github.com/user-attachments/assets/a401ccfa-002d-4423-a3ec-8df182f1032d)

Go back to HAProxy, and wait a few minutes. You should get a new "server1 is UP" log, stating the Layer7 check passed

## Submit: Screenshot of logfile showing Layer 7 Down/Up messages

![image](https://github.com/user-attachments/assets/a203bf08-1f63-43da-a91c-d85ad9b38a7f)

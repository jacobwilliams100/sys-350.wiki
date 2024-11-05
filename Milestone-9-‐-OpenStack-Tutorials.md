# 3. Learn about OpenStack services and their functions

Our system meets the recommended specifications.

![{5202A173-64D1-4BC9-903F-E1D48E875866}](https://github.com/user-attachments/assets/891b523f-396c-413e-afaf-72e53f7481c4)

## Services

List registered microstack services with ```microstack.openstack catalog list```

![{764CECCA-2C36-4E6D-AF7E-A967996665F3}](https://github.com/user-attachments/assets/7c4bc15b-ea44-4d58-be2c-3d7c1fa668a3)

Each service has three endpoints:
* internal provides access for other OpenStack services.
* admin provides access for the admin project.
* public provides access for other projects.

## Keystone

Microstack uses keystone to manage identities, domains and projects. It is what it uses to handle **authentication**

To list all users, run ```microstack.openstack user list```

![{3BA7791D-E6EB-4A04-B5B7-AB019B9D356A}](https://github.com/user-attachments/assets/147d8609-1c4c-4125-9100-8bd395f62aae)

## Glance

Micostack uses Glance to manage images (templates for provisioning instances)

list all of microstack's instances with ```microstack.openstack image list```

![{DF98EC56-21FC-49D4-A12D-D24C385FC630}](https://github.com/user-attachments/assets/21c9c3a5-7f31-4f38-9b69-3f0a8e4d988f)

CirrOS is already present in Glance

## Neutron

Neutron is how MicroStack manages networks and network devices. This includes virtual networks, subnets, routers, and security groups.

To list all of MicroStack's virtual networks, use ```microstack.openstack network list```

![{43F5910D-D39B-4DB6-91E4-231E4768ACB1}](https://github.com/user-attachments/assets/a608078e-3b01-4a28-aa22-ef4552aaabc0)

## Nova

Nova is how MicroStack manages computing resources. It handles scheduling, resource provisioning, and termination.

List all hypervisors managed by Nova with ```microstack.openstack hypervisor list```

![{F644843D-FE4D-41C3-9C56-FA624D4BD5E4}](https://github.com/user-attachments/assets/9b8c0b8c-e7bb-44cf-a7e3-76ff913fa504)

# 4. Navigate through the OpenStack dashboard menu

The dashboard is how we manage Microstack

## Change the theme

Go ahead and sign in to the MicroStack dashboard with your credentials

(if you forget your password, you can retrieve it with ```sudo snap get microstack config.credentials.keystone-password```)

![{1BDA2F8D-A942-456B-A3A5-42747A9F6AB5}](https://github.com/user-attachments/assets/1c4173f3-804a-4dc3-b329-e3075113a6de)

Go to Admin->Themes

![{78C7424E-B993-41C3-8CD4-7E5FD3E419CF}](https://github.com/user-attachments/assets/d2ee8405-8827-4812-acd4-2bca1bc64f89)

Picking a different theme will change the visual appearance of the Dashboard

![{53E61F41-A08D-4E25-984E-19BE45D4D4CA}](https://github.com/user-attachments/assets/62a0dc9c-1c49-4811-9973-7a4c53801d67)

## Change Admin password

Go to admin->Settings

![{78C7424E-B993-41C3-8CD4-7E5FD3E419CF}](https://github.com/user-attachments/assets/d2ee8405-8827-4812-acd4-2bca1bc64f89)

and on the left bar, click "Change Password"

![{51CF86BF-A659-480D-AA2D-A64574EFFCE0}](https://github.com/user-attachments/assets/12e36439-7d6d-4324-8271-cd17466d39af)

Here, you can change your password. This is a good idea, because the default one is kind of unwieldy. You will need to log back in afterward.

![{EF026448-A76B-4FAB-91B2-7F97A3691120}](https://github.com/user-attachments/assets/4a8349f6-a472-4fc7-9adb-d23be0cdff90)

Also on this menu, ```Openstack RC File```

![{B602EC60-A55D-42DD-BD29-678F1C509C15}](https://github.com/user-attachments/assets/6e5b0df2-006a-4a84-b7a7-e9d6b49e201b)

And execute it: ```source ~/Downloads/admin-openrc.sh```

![{8E428DDB-3181-4750-9EDF-37A4C6E174E6}](https://github.com/user-attachments/assets/8a32c8d4-1d67-4bee-8996-20c025e050bb)

Enter your new password

This is necessary for us to continue managing MicroStack from the command line.

### Adding a new admin

(go to the "users" menu on the sidebar)

![{195D6485-195F-4E5D-B049-378BE8457B43}](https://github.com/user-attachments/assets/7c8f2a1f-3545-4567-b2b8-28ee94242198)

Relog as this new account and repeat the Open RC process:

![{C3014CC1-B21A-47B6-8CB8-19F054D919B7}](https://github.com/user-attachments/assets/b9a83fac-3a25-4bcc-98f1-77750b7ba656)

![{52B94117-D0C5-40BB-A129-941A106DE87D}](https://github.com/user-attachments/assets/99c6709b-0c84-4bc5-b837-d3acfd530959)

## Navigate through the project menu

Click the "admin" icon in the upper left, and you can see the current project. So far, there are no others.

Click "Project on the left to go to the project menu

![{5509C2E3-995C-49BF-8E3E-BE4CFCB6062A}](https://github.com/user-attachments/assets/d4fe5790-4f97-4f1b-960f-1775f6b33e60)

API Access has to do with API endpoints

Compute has to do with computing resources

Network has to do with networking resources

To list all images for project "admin" go to Project->Compute->Images

![{DEF3EF47-2F92-4866-98B1-2E3EC5F8845C}](https://github.com/user-attachments/assets/291c1655-c724-40d5-9713-4687fd0a3cea)

We only have the Cirros image so far.

## Navigate through the admin menu

If we go to Admin->Compute->Hypervisors, we can see all hypervisors. Explore other sections of the Admin menu

![{C2E6CB9F-3AA2-4E26-AC64-DAF152C1E8D4}](https://github.com/user-attachments/assets/6c927501-14ca-458b-9d96-e048e5ff67d9)

![{393FD556-05C3-4F23-A0C4-FAAFEC081A07}](https://github.com/user-attachments/assets/e756aa76-92d9-453b-a474-b8dbf6f605f6)

## Navigate through the Identity Menu

The Identity menu (also on the left bar) has 5 sections:

* Projects (access to project accounts)

* Users (access to user accounts)

* Groups (access to user groups)

* Roles (Access to user roles)

* Application credentials (access to application credentials)

For example To list all user user roles, go to Identity->Roles

![{A9F85288-2804-4F7C-9143-7902B99361BB}](https://github.com/user-attachments/assets/8db07a3b-3a71-4599-b586-14d5fc8a1878)

# 5. Manage instance templates, including images and flavors

## Manage Images

Images are roughly equivalent to vcenter's templates. They contain a guest OS and are used for provisioning instances. '

Let's start by downloading the Ubuntu 20.04 LTS image at: 

https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64-disk-kvm.img?_gl=1*ook7lr*_gcl_au*MzQ0MDkzMzkxLjE3MzAyOTUzMTM.&_ga=2.91766234.1152698332.1730295311-1441464494.1730295311

![{C5CDC2BE-B67C-4462-A967-C2770FE39524}](https://github.com/user-attachments/assets/805a227d-d47d-4dde-8c25-7977b7407a08)

To upload the image to Glance: 

```microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal```

Output should look something like this

![{51E6D539-48DD-4D97-BF24-D8304E692B0B}](https://github.com/user-attachments/assets/7fc4dd96-dd00-430f-a31a-0ae548569d15)

to list all images, run ```microstack.openstack image list```

![{0DF991C7-E1B0-404C-BE74-96B82E607BD8}](https://github.com/user-attachments/assets/86a7c613-ca16-4e35-b81e-5b5dba6e3115)

As we can see, the ```ubuntu-focal``` image was added

Back on the web UI, if we go to Admin->Compute->Images

It is now available here as well

![{A4812700-1F73-4ED9-B3D0-1393B76381E6}](https://github.com/user-attachments/assets/34c12663-8e60-4da2-826b-859e9d37a0a1)

You can also upload images using this menu by clicking the "Create Image" button

![{D7D2E714-4F91-4E35-968E-74FEED3218BE}](https://github.com/user-attachments/assets/ad5d4c82-9042-467d-a95e-6a92750849f7)

## Manage flavors

Flavors are used alongside instances to choose which/how much resources are assigned to a VM. They are equivalent to vcenter's Customization Specifications.

To create a basic flavor, run ```microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor```

![{8AA7402F-DA6D-479B-B610-67438CC19FF6}](https://github.com/user-attachments/assets/c9c1d7bd-d2ac-4827-90da-c36eb70d953f)

To list all flavors, run ```microstack.openstack flavor list```

![{7DAFA977-8DF3-4C6C-965D-6C23BB8BB365}](https://github.com/user-attachments/assets/61da674e-451b-4712-b440-fd341274b675)

As we can see, the new ```myflavor``` is now here

We can also create the flavor in the web UI by going to Admin->Compute->Flavors->Create Flavor

![{09948504-5EDC-49A8-A1FA-5C09477C5E60}](https://github.com/user-attachments/assets/f88c803d-fb8c-4555-912c-1ac4bd4e9f0b)

![{63238956-B409-4EE6-AA43-671980F15EA6}](https://github.com/user-attachments/assets/bdc2697e-8b4f-4dbf-9f39-aef45791cc0f)

# 6. Use the concept of domains, roles, users and groups to manage identities

## Manage Domains

Domains are high-level collections of projects, groups, and users. They are used for multi-tenancy in MicroStack/OpenStack

We will create a simple domain with ```microstack.openstack domain create --description "test" newdomain```

![{754BE311-2660-40DD-9B6F-743670202DC4}](https://github.com/user-attachments/assets/a33bab87-9a73-4ceb-83c0-13f193a70f39)

Then list all domains with ```microstack.openstack domain list```

![{3B5FBB06-3702-4C68-8045-FE942832D1DC}](https://github.com/user-attachments/assets/e9fcbc94-913c-4eb4-af2f-4eb68644df57)

We create a new admin user for this domain with:

```microstack.openstack user create --domain newdomain --password admin admin```

and

```microstack.openstack role add --domain newdomain --user-domain newdomain --user admin admin```

![{C4B0DFFA-7F76-4F79-9F62-FD8C3BCF1E35}](https://github.com/user-attachments/assets/ea0fefca-0a6f-464b-8fb2-3ae9dfdb2df1)

You need to complete an extra step to enable multi-domain to get this to work properly.

```sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF```

```OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = TRUE```

```EOF```

You should now be able to log into the web UI with these credentials

![image](https://github.com/user-attachments/assets/f64e4593-028f-412b-84df-284c28956f02)

Success!

![image](https://github.com/user-attachments/assets/c65798c5-0095-48c6-a1b1-71a92c1e58cb)

## Manage Roles

Roles are used for managing RBAC in OpenStack, for domains and projects. All roles are shared across all domains.

Create a new role "member" with ```microstack.openstack role create _member_```

![image](https://github.com/user-attachments/assets/e0c68568-a78a-4658-887e-9daa3f21ed40)

List all existing roles with ```microstack.openstack role list```

![image](https://github.com/user-attachments/assets/f18872cb-8632-4abf-b966-70ff96db3240)

## Manage Projects

Projects are used to organize resources such as instances and volumes. One domain can have multiple projects inside.

We will create a project "newproject" in the domain "newdomain" with the following command:

```microstack.openstack project create --domain newdomain newproject```

![image](https://github.com/user-attachments/assets/aff2a551-0a70-45f9-818a-3e72836c7944)

To list all projects, do ```microstack.openstack project list --domain newdomain```

![image](https://github.com/user-attachments/assets/db5535d7-d183-4ae0-b6e0-f136df565796)

Back on the web interface, go to Identity->Projects and click "Create Project"

![image](https://github.com/user-attachments/assets/815a5809-a6c2-43af-a3f5-bfedb949b258)

We can create a project this way too

![image](https://github.com/user-attachments/assets/9582ce09-9156-4bbe-b0b0-db092eca2eeb)

## Manage Users and Groups

Users and groups are entities given access to resources within projects and domains (via roles). One domain can contain multiple users and groups.

We will create a new user "newuser" with password "newpassword" within "newdomain" with the command ```microstack.openstack user create --domain newdomain --password newpassword newuser```

![image](https://github.com/user-attachments/assets/971abed8-71bb-4c07-a44a-fdd7a31a83e8)

To list all users in domain "newdomain", run ```microstack.openstack user list --domain newdomain```

![image](https://github.com/user-attachments/assets/29119702-1c0e-425f-a4f8-03da22bbadfa)

We will create a new group "newgroup" in domain "newdomain" with ```microstack.openstack group create --domain newdomain newgroup```

![image](https://github.com/user-attachments/assets/2ee6ef8e-d7e5-4023-a8df-f01b5af0b46d)

To list all groups in the domain "newdomain", ```microstack.openstack group list --domain newdomain```

![image](https://github.com/user-attachments/assets/8f9a5e4f-1ac8-458d-8735-5d3585c0114d)

Switch to the web UI and go to Identity->Users and click "Create User"

![image](https://github.com/user-attachments/assets/18aa1d51-a278-4e92-9671-76831b0b2256)

We can create a user from this screen too.

![image](https://github.com/user-attachments/assets/a38bbe55-c767-457b-9edc-648d5d89f995)

Whether created from the CLI or GUI, you should be able to see the new user "newuser"

![image](https://github.com/user-attachments/assets/14a30101-c367-4683-bf6b-65f683d81aec)

Now go to Identity->Groups and click "Create Group"

![image](https://github.com/user-attachments/assets/5b0cf6c8-60f5-4b11-8802-93c164a2b078)

We can create a group from this screen too.

![image](https://github.com/user-attachments/assets/67dfeda4-6bdc-44a4-8526-0d08ab6a0565)

Whichever way you created "newuser", it should now be visible on this screen.

![image](https://github.com/user-attachments/assets/0486c721-b89d-4a9c-8b85-a458efc38f7c)

## Manage Membership and Assignments

We will add newuser to newgroup on newdomain with the following command:

```microstack.openstack group add user --group-domain newdomain --user-domain newdomain newgroup newuser```

![image](https://github.com/user-attachments/assets/4d89b371-12aa-40ee-8e58-fd6bf7ffc57c)

We will assign the member role to the newgroup group on the newproject project with the following command:

```microstack.openstack role add --project newproject --project-domain newdomain --group newgroup --group-domain newdomain member```

![image](https://github.com/user-attachments/assets/996c1b35-17d0-460e-ab48-89150e7ce337)

Back on the web UI, go to Identity->Groups, and under actions, click "Manage Members"

![image](https://github.com/user-attachments/assets/8de6a18a-37e6-484e-9963-f289da565b03)

Notice user "newuser" has been added to the group. Click "Add Users"

![image](https://github.com/user-attachments/assets/fa6ddf8f-a50f-4e1d-abe1-bffd0a45e303)

We can add users to groups from this screen too.

![image](https://github.com/user-attachments/assets/4a40434a-fb38-4c17-b900-03d230bd8a04)

Go to Identity->Projects and click "Manage Memebers"

![image](https://github.com/user-attachments/assets/015617d7-c806-4d79-ae9e-c3812b83f7f6)

Under the "Project Groups" tab, we can add groups to projects

![image](https://github.com/user-attachments/assets/a7683c25-70ca-4d0c-9edc-ece874729c54)

## Finishing Setting up Admin User

To finish setting up the "admin" user in "newdomain" we need to assign the roles member and admin to this user in the project newproject. Use these commands:

```microstack.openstack role add --project newproject --project-domain newdomain --user admin --user-domain newdomain member```

```microstack.openstack role add --project newproject --project-domain newdomain --user admin --user-domain mydomain admin```

![image](https://github.com/user-attachments/assets/7f7df12b-a76c-41af-b616-af39c45ac3a5)

Back on the web UI, click the dropdown in the upper-left and select newproject

![image](https://github.com/user-attachments/assets/b864d806-1c9b-4dc0-b4cf-5a83ce5f630a)

To download the RC file, go to Admin->OpenStack RC File

![image](https://github.com/user-attachments/assets/de4de2d8-b678-41bd-bccd-ab812feba836)

![image](https://github.com/user-attachments/assets/023f1029-05d7-4219-98d6-99d275bba049)

We will not proceed with executing the file because it caused problems the first time I did this in the tutorial.

# 7. Multi-tenancy

## Enable Multi-Tenancy

OpenStack is multi-tenant by default; Multi-tenancy allows multiple organizations to use the same OpenStack server simultaneously. OpenStack uses its identity features to sort tenant resources. Specifically, using domains, users, groups, and projects.

Microstack will need to have a setting changed to allow for multiple domains. We already did this in part 6, but here is a refresher.

```sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF```

```OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = TRUE```

```EOF```

Each domain has its own set of accounts and roles.

## Switch to the User Account

Log into the web UI with the newuser account

![image](https://github.com/user-attachments/assets/acc7383f-d8a6-4526-997d-38ce08d6fa46)

Download the OpenStack RC File

![image](https://github.com/user-attachments/assets/f2941acc-13df-4315-9232-6674f7c37b3f)

And run it with ```source ~/Downloads/myproject-openrc.sh```

![image](https://github.com/user-attachments/assets/d62806f5-c72b-4225-ba40-91737a86ff07)

## Manage Global Resources

In OpenStack, global resources are shared across all projects and domains and can be managed by all users with the "admin" role assigned. Tenent resources are limited to a single project or domain, of which "member" users can manage.

To list all images, execute ```microstack.openstack image list```

NOTE: I could not access this after using the RC file from the last step. So I re-remoted as the default admin user to get this to work again.

![image](https://github.com/user-attachments/assets/b90f3458-a75c-49b6-a674-ca1876e3c90e)

We can also open the web UI and go to Project->Computer->Images

![image](https://github.com/user-attachments/assets/0cc73864-075d-46aa-b311-92e9b0a4d027)

## Manage Tenant Resources

We need to install some things to get this to work properly.

Install python3-pip and python 3.10 with ```sudo apt install python3-pip python3.10-venv -y```

![{56C961DB-5683-47DA-8DF9-564E14C03704}](https://github.com/user-attachments/assets/4d5c6a2a-9a84-444d-9a2d-b3aaa2e85b55)

startup venv with ```python3 -m venv venv```

![{6582CBE7-A270-4E37-BA7E-1710DBBDBE80}](https://github.com/user-attachments/assets/cc534d55-c25c-4639-9b36-1c72a03bc8db)

execute venv with ```source venv/bin/activate```

![{8EFE9A0C-0797-4DED-A4B1-06C7DA72D99A}](https://github.com/user-attachments/assets/a15e709a-fb70-44a7-8189-8ed41ca0cf05)

Install openstack client with ```pip install python-openstackclient```

![{E5E2B5A3-949C-427A-BAF3-5A4D87A197AB}](https://github.com/user-attachments/assets/05a226d5-3dca-4289-9691-6f4279f4abcd)

executing OpenRC file for newuser with ```source newproject-openrc.sh```

![image](https://github.com/user-attachments/assets/78a95f1a-c5bc-42ba-80e6-c5b7ead2918b)

Then, create a key pair for this user with ```openstack --insecure keypair create --private-key ./newkeypair.pem --type ssh newkeypair```

![image](https://github.com/user-attachments/assets/c52e0c36-c764-4dde-ba17-c02acb7c290f)

Back in the web UI, go to Key Pairs in the sidebar and you will see that the key pair has been added!

![image](https://github.com/user-attachments/assets/b1d74122-9e3d-420a-bc59-da4791d3eb01)

![image](https://github.com/user-attachments/assets/0d5d4cb4-9adf-4fa1-bf8b-c3739d27cd7d)

# 8. Networks

## Credentials

I tried a really long time to log in and send commands as "newuser" from the CLI and I couldn't get it to work, issue with certificates. So I will simply proceed as the admin account. But I will show tasks as newuser from the web UI where possible.

## Display Network Topology

**Neutron** is how microstack handles network resources. It can set up networks, subnets, virtual routers, floating IPs, and security groups for the sake of setting up robust, fully-featured virtual networks for the virtual machines.

To display network topology in the web UI, go to Project->Network->Network Topology

![image](https://github.com/user-attachments/assets/c3871756-4f85-46c5-9845-cb1585284e8a)

At this moment, we can only see external-network.

## Manage Networks and Subnets

In the CLI, we will create a new network called "newnetwork" with the command:

```microstack.openstack network create newnetwork```

![image](https://github.com/user-attachments/assets/acef28c1-af58-4c1f-83fb-33ea646dd164)

To list all networks, use ```microstack.openstack network list```

![image](https://github.com/user-attachments/assets/b589be77-4fad-4048-b419-5d33d6f298e6)

To create a new subnet "newsubnet" on network "newnetwork", run: 

```microstack.openstack subnet create --network newnetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 newsubnet```

![image](https://github.com/user-attachments/assets/8d06e208-e186-44aa-aee3-bee44e1a6c80)

To list all subnets, use ```openstack subnet list```

![image](https://github.com/user-attachments/assets/e0216d83-0aa3-4078-953e-72d883497ca6)

On the Web UI, go to Project->Network->Networks and click "Create Network"

![image](https://github.com/user-attachments/assets/3b1eab5b-92c9-47b8-82fd-a22cf089c47e)

We can create a network from here as well.

![image](https://github.com/user-attachments/assets/72d72b79-678a-4e9d-87b4-b7020c803529)

Now go to subnet from the top bar, you can create a subnet from this window as well.

![image](https://github.com/user-attachments/assets/c56ae975-5cc5-464f-a4e0-f2ee54611633)

You define details in the third tab, "Subnet Details"

![image](https://github.com/user-attachments/assets/81b316d9-2a77-4cc5-9b46-018e977d1db4)

## Manage Routers

We will create a new virtual router called "newrouter" with the following command:

```microstack.openstack router create newrouter```

![image](https://github.com/user-attachments/assets/0e108f6c-0566-4790-91d8-73edbc535bbe)

To list all routers, use ```microstack.openstack router list```

![image](https://github.com/user-attachments/assets/f2ab6e87-7f1d-4899-ab4d-752be4fb707d)

We will set "external-network" as the gateway for "newrouter" with ```microstack.openstack router set --external-gateway external newrouter```

![image](https://github.com/user-attachments/assets/37d39cf9-ab2e-43bb-b0bc-3b16028f5d21)

To add "newrouter" to "newsubnet", use ```microstack.openstack router add subnet newrouter newsubnet```

![image](https://github.com/user-attachments/assets/dcef963f-dd66-49f7-86b7-a29d35997f25)

Go to the web UI and go to Project->Network->Routers and Click "Create Router"

![image](https://github.com/user-attachments/assets/0c0613d6-623a-4a37-a867-ee216049ff08)

We can create a router from here too.

![image](https://github.com/user-attachments/assets/84214598-ff09-4781-9761-1faf85d86b5d)

It should now be available in Neutron

![image](https://github.com/user-attachments/assets/df93c598-70a4-4bb9-8d78-a39471b93c57)

Click on its name and go to the interfaces tab, and click "Add Interface"

![image](https://github.com/user-attachments/assets/34620c12-a407-482a-bb80-072eacb57d06)

We can use this screen to add newnetwork (with newsubnet) to the router

The new interface should now be in Neutron's database

![image](https://github.com/user-attachments/assets/1358d912-0d4e-4cba-a260-6348d6657215)

![image](https://github.com/user-attachments/assets/f1d17e1e-d13c-49d8-9e1c-584661f68dde)

## Manage Floating IPs

To allocate a floating IP, use the command "microstack.openstack floating ip create external"

![image](https://github.com/user-attachments/assets/0c907675-31b9-44db-a378-e71c62c01a6a)

List all floating IPs with ```microstack.openstack floating ip list```

![image](https://github.com/user-attachments/assets/241f1752-3e8f-4a26-b9c3-b349250020c6)

In the Web UI, go to Project->Network->Floating IPs, click "Allocate IP to Project"

![image](https://github.com/user-attachments/assets/396173a1-0560-4b9d-9767-bfd4e972a90e)

From this screen, you may allocate an IP from a virtual network.

![image](https://github.com/user-attachments/assets/ed4ca2ca-edcd-4f59-b495-988da9e439a5)

It will now be available in the Neutron database.

![image](https://github.com/user-attachments/assets/66c546f1-ea6f-451b-af86-7337b7e61b32)

## Manage Security Groups

We will create a new security group with the command: ```microstack.openstack security group create newsecuritygroup```

![image](https://github.com/user-attachments/assets/9b7a1000-a3e1-4afc-8f79-e615ba1db280)

To list all security groups, use ```microstack.openstack security group list```

![image](https://github.com/user-attachments/assets/5c7440e1-f2d5-4c1e-9eb1-7ced2495cd8c)

We will add a simple rule to the security group with:

```microstack.openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress newsecuritygroup```

![image](https://github.com/user-attachments/assets/49a7dcea-9264-47f9-9438-32c55ae31794)

To list all rules in the security group, use ```microstack.openstack security group rule list newsecuritygroup```

![image](https://github.com/user-attachments/assets/864a0f59-fc55-4dac-8ba4-2eda57b57ea5)

On the web UI, go to Project->Network->Security Groups and click "Create Security Group"

![image](https://github.com/user-attachments/assets/833265c0-2056-4921-acca-7169b22cd982)

We can create a security group from here too.

![image](https://github.com/user-attachments/assets/c52c876b-ef0d-4ac3-b646-1c3cb9a93fb5)

Notice the list has populated with default rules. Click "Add Rule" to change it up

![image](https://github.com/user-attachments/assets/f4870346-c89b-4372-bb41-64ed91ed2c77)

We can create Security Group rules here too.

![image](https://github.com/user-attachments/assets/fa590b48-e157-412a-95be-bdc4de7e4360)

The new rule should now be visible.

![image](https://github.com/user-attachments/assets/0c59a99a-0c08-4ff5-800c-54c1194cad39)

# 9. Instances

## Credentials

Once again, I cannot get credentials to work properly other than the default admin from the CLI so I will simply use that. I will try to show commands on the web UI as myuser whenever possible.

## Launch Instances

We will create a simple ubuntu-focal instance "newinstance" on "newnetwork" with the following command:

```microstack.openstack --insecure server create --flavor myflavor --image ubuntu-focal --network newnetwork --key-name newkeypair --min 2 --max 2 newinstance```

NOTE: I had to manually create newkeypair in here to get this to work

![image](https://github.com/user-attachments/assets/d7ccf3b0-97c2-4161-9a98-33fda78ba6b8)

![image](https://github.com/user-attachments/assets/6823d05d-986f-4617-a59a-893add0a3a01)

Launching takes a minute. Wait a second, and then view all instances with ```microstack.openstack server list```

![image](https://github.com/user-attachments/assets/92cbc93c-e933-4479-a6c6-f01ededcfb88)

Notice, the new instances are here.

Now on the Web UI, go to Project->Computer->Instances, click "Launch Instance"

![image](https://github.com/user-attachments/assets/c63a9287-dd2c-4e3f-bd95-a0e29fcfbf2e)

We can create instances from here too! Set these settings and leave the rest default

![image](https://github.com/user-attachments/assets/d86ee11c-0cd6-4ca8-9219-6897ade728cf)

![image](https://github.com/user-attachments/assets/ae1e28d3-ad09-4a6c-8cd8-5b0be646a29e)

![image](https://github.com/user-attachments/assets/d102f50f-d108-49af-8353-a1e6653be92a)

Then click "Launch Instance" It will take a second to spin up the new instances, but they should load after a bit and be available in the Instances page.

![image](https://github.com/user-attachments/assets/0b6a9fd4-9cbb-4b1c-b1a8-fe7cfc3c12c0)

## Associate Floating IP

We use the following commands to associate a floating IP with newinstance-1

```IP=$(microstack.openstack floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')```

and

```microstack.openstack server add floating ip newinstance-1 $IP```

![image](https://github.com/user-attachments/assets/0e6136e5-58c8-4673-a739-ba2ea2978d28)

![image](https://github.com/user-attachments/assets/3949cd77-a5a5-4a57-9b32-c6b49a90ebda)

On the Web UI, go to Project->Compute->Instances and for newinstance-1, go to Actions->Associate Floating IP

![image](https://github.com/user-attachments/assets/4753eb74-ad48-4ec5-9975-8d52f2298757)

From here, you can associate a floating IP Address with an instance

![image](https://github.com/user-attachments/assets/727b2013-bdf9-48c0-bb14-4dd74be67ea2)

Notice, newinstance-1 now has this IP address

![image](https://github.com/user-attachments/assets/7258989c-6aed-4289-a8dc-91c0da09ca39)

## Attach Security Group

Before we do anything with SSH, we must narrow down the default permissions of the key newkeypair.pem. Do this with: ```chmod 0400 newkeypair.pem```

![image](https://github.com/user-attachments/assets/000e882e-add6-4f19-9fb6-2000bcac3d0c)

To attempt SSH into the instance, use:

```IP=$(microstack.openstack floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')```

and

```ssh -i ~/Downloads/newkeypair.pem -o ubuntu@$IP```

![image](https://github.com/user-attachments/assets/4bd12d56-b264-4058-bcf7-4212fe7b159a)

For some reason it worked perfectly the first time, which shouldn't be true because the default security group does not allow ingress SSH. This may be because we are the admin user. So we will pretend it failed and make the required changes to the security group.

Run: ```microstack.openstack server add security group newinstance-1 newsecuritygroup```

![image](https://github.com/user-attachments/assets/936df0f6-ab4d-4ea3-ace5-e333f1de3d91)

Open the web UI and go to Project->Computer->Instances and for newinstance-1, go to Actions->Edit Security Groups

![image](https://github.com/user-attachments/assets/a63410c9-4b89-4a05-b806-0fb0ac2d7311)

We will add newsecuritygroup from All Security Groups and Save.

![image](https://github.com/user-attachments/assets/3206ae42-ffeb-495b-9c4b-e07f149f7199)

## Access Instances

Try again to SSH into newinstance-1

![image](https://github.com/user-attachments/assets/3254bf55-0aa0-499c-947c-771ed793748e)

It worked!

Disconnect with ```exit```

![image](https://github.com/user-attachments/assets/795bd52b-1d00-4a98-80d3-397802119e51)

## Delete Instances

To delete newinstance-2, use ```microstack.openstack server delete newinstance-2```

![image](https://github.com/user-attachments/assets/427ca7b9-f061-46b3-8148-f3142bc86940)

In the Web UI, go to Project->Computer->Instances and for myinstance-1, go to Actions->Delete Instance

![image](https://github.com/user-attachments/assets/284d7228-bd11-44e1-83d3-383949a4f74d)

I deleted both of them and now they are gone.

![image](https://github.com/user-attachments/assets/d5121d66-affb-4c54-99ee-8020236a237d)

# Reflection

I thought this was a pretty good way to learn about The basic functionality of OpenStack. It contained a decent theoretical explanation of the different services that allow OpenStack to function properly. However, it is clear that these tutorials do not 100% carry over to MicroStack, and at times I felt like I was fighting the program to complete tasks that seemed like they should have been simple. Examples of this include changing CLI user with OpenRC files and enabling multi-domain support. I think that Ubuntu should create a version of this tuorial for MicroStack specifically. Lastly, I enjoyed learning about how to handle virtualization tasks from a command line interface (as opposed to vCenter's GUI) because it opens the potential for shell scripting.

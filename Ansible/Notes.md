# Ansible

#### Table of Content
1. Introduction
    1. [Configuration Management](#configuration-management)
    2. [Uses of Configuration Management](#uses-of-configuration-management)
    3. [Configuration Management Tools](#configuration-management-tools)
    4. [Introduction to Ansible](#introduction-to-ansible)
    5. [History of Ansible](#history-of-ansible)
    6. [Features of Ansible](#features-of-ansible)
    7. [Architecture of Ansible](#architecture-of-ansible)
2. [Steps to Install Ansible on AWS EC2 (Control Server)](#steps-to-install-ansible-on-aws-ec2-control-server)
3. [Inventory](#inventory)
    -  [How to Create Inventory File & Execute It](#how-to-create-inventory-file--execute-it)
4. [Playbook](#playbook)
    1. [Static Website Deployment Playbook](#1-how-to-create-playbook-file-to-deploy-tooplate-static-website-on-nginx-server)
    2. [Create User Playbook](#2-how-to-create-playbook-file-to-create-user)
    3. [MySQL Installation Playbook](#3-how-to-create-playbook-file-to-install-mysql-server--enable-it)
5. [Adhoc Commands](#adhoc-commands)


## Configuration management

- It is the process that ensures every server created in an infrastructure is set up, behaves, works & performs in a uniform way.
- All servers created will look the same, work & give result in same way
- It helps maintain consistency, repeatability & reusability across different systems.

## Uses of configuration management

1. Ensures consistency
2. Infrastructure scaling
3. Automatic application deployment
4. Automating server configuration

## Configuration management tools
1. Ansible
2. Puppet
3. Chef
4. SaltStack

## Introduction to ansible

- It is free and open source automation tool.
- It is used to configure systems, manage tasks on multiple servers &  install software(packages) automatically.
History of ansible

## History of ansible

- Ansible was created by a person named Michael DeHaan in 2012.
- It was first released as an open source project on GitHub.
- Due to its growing popularity RedHat acquired ansible.
- Today ansible is very popular and widely used in DevOps & cloud environment.

## Features of ansible

1. It is free and open source
2. Supports multiple platforms (linux, cloud, containers & windows)
3. Secure communication as ansible uses SSH keys
4. Supports scalability
5. Integrates with DevOps tools
6. Easy YAML syntax
7. Uses playbook & inventory files

## Architecture of ansible

![Architecture of ansible](./image.png)

1. **Central control server (Ansible server)**
    - It is the main server where the ansible is installed.
    - It is main system from which ansible runs & manages all automation tasks on targeted servers
        - It reads the inventory file & executes the playbook files where the instructions are defined
        - It will connect to target servers using SSH & will push tasks to target servers.
2. **Inventory**
    - It is the list of all servers that ansible needs to manage & this file will target the servers to automate the task.
    - It will tell ansible which server to connect to and it contains of IP addresses, DNS name, hostnames or groups.

3. **Playbook**
    - It is the file where in we write YAML syntax(step by step instructions) that ansible should execute on target servers

4. **Target servers**
    - Targeted servers are servers where ansible should automate the tasks & applies configuration
        - Here ansible shouldn't be installed as it only requires SSH access

## Steps to install ansible on AWS EC2 (Ansible Control Server)
1. Go to the AWS console and create a new EC2 instance that will act as the ansible server (Control Node) & While
launching the instance, select ubuntu as the operating system, choose an instance type such as t2.micro, t3.micro,
t2.medium, or t3.medium, create a new key pair, allow SSH (port 22) in network settings, set storage, launch the
instance & connect to the EC2 instance.
2. After connecting update the package repository, install ansible & Verify installation.
Commands : 
    ```
    sudo apt update
    sudo apt install ansible -y
    ansible -- version
    ```
3. Create a key pair file on the ansible server using the same name as the downloaded key pair.
Command : `nano <keypairname.pem>`
4. Paste the content of the downloaded .pem file, save and exit.
5. Change the permissions of the key pair file to allow read-only access for the user.
Command : `chmod 400 <keypairname.pem>`

## Inventory

Inventory file is used to define the target servers that ansible will connect to from the central control server.
 
Syntax :
```
[group-name]
public_IP of instance1
public_IP of instance2

[group-name:vars]
ansible_user=user_name
ansible_ssh_private_key_file =< path-of-key-pair>
```
- **group name :**
It is used to logically group multiple servers & you can run a playbook on all servers in this group at once.
- **public_IP of instance1 & instance2 :**
This line represent the public IP address of EC2 instance.

- **[group-name:vars] :**
This section is used to define variables for the entire group & any variable defined here applies to all servers
inside group name therefore it avoids repeating the same variables for each host.
- **ansible_user=user_name :**
It specifies the remote user that ansible will use to connect to the servers.
For ubuntu EC2 instances the default user is usually ubuntu.

- **ansible_ssh_private_key_file =< path-of-key-pair> :**
It specifies the private key (.pem file) used for SSH authentication & ansible uses this key to connect securely
to the managed servers.

### How to create inventory file & execute it.

1. Create the inventory file
command : nano inventory
2. Write the seript to configure the inventory file:[inventory file](inventory.yaml)

3. Verify whether ansible is installed correetly and working on the central control server itself.
    ```
    - command : ansible localhost -m ping
    - output : localhost | SUCCESS => {
               "changed": false,
               "ping": "pong"
                }
    ```
    - pong means ansible is working fine.
    - to verify ansible installation & to confirm ansible is functional before connecting to remote servers

    > Important note : This command does not require inventory file, SSH key, remote servers.You can use this command before creating the inventory file as well.

4. Pass the command to verify whether the inventory file is correctly targeting and connecting to the servers defined under a specific group &
then provide "yes" to confirm verifying the connection.
    ```
    command : ansible <group-name> -i inventory -m ping
    output : 43.113.176.65 | SUCCESS => {
             "changed": false,
             "ping": "pong
             } 

             84.149.128.14 | SUCCESS => {
             "changed": false,
             "ping": "pong
             }
    ```
>> Add Host Keys

    Run this command from your Ansible control node:

    ssh-keyscan -H 13.235.60.243 >> ~/.ssh/known_hosts
    ssh-keyscan -H 13.201.241.135 >> ~/.ssh/known_hosts

## Playbook
- It is an YAML file that consists of the set of instructions/tasks that needs to be executed in the targeted servers.
- It is structured, reusable, easy to understand and it automates the tasks.
- You Can take help of ansible documentation to write playbook [ansible collection index](https://docs.ansible.com/projects/ansible/latest/collections/index.html)

Syntax :

    ---
    - name: <name of playbook>
      hosts: <groupname_for_servers>
      become: yes
      tasks:
        - name: <particular_task_name>
        <module>: <task details>

        - name: <particular_task_name>
        <module>: <task details>

1) `---`: Indicates the start of a YAML file & it's recommended best practice for playbooks.
2) `- name: <name of playbook>` :It is the overall name of playbook that helps understand the purpose of playbook while execution.
3) `hosts: <groupname_for_servers>` : It specifies which servers the playbook will run on & the group name must exist in the inventory file.
4) `become: yes` : It enables sudo or root privileges & it's required for installing software or changing permissions etc.
5) `tasks:` It contains the list of tasks to be executed & here the tasks run sequentially (from top to bottom).

6) `- name: <particular_task_name>` :It deseribes the specific task being performed.
7) `<module>: <task details>` :It defines the ansible module that performs the action where in task details contain parameters and values for that module.

### 1.How to create playbook file to deploy tooplate static website on nginx server.
1. Create the playbook file
command : `nano statiewebsite_playbook.yaml`
2. Write an ansible playbook(YAML file) to deploy tooplate static wesite on nginx server.
[staticwebsite_playbook.yaml](staticwebsite_playbook.yaml) :
3. Execute the ansible playbook
command : ansible-playbook -i inventory staticwebsite_playbook.yaml
4. Connect to target servers and check nginx version, nginx status & tooplate folders and files in nginx path.
5. Change the inbound rules of target servers and add rule of http & save it.
6. Copy public_IP of target servers and verify it's accessibility -- > `http://<public_IP>:80`

### 2.How to create playbook file to create user.

1. Create the playbook file
command : nano create_user_playbook.yaml
2. Write an ansible playbook(YAML file) to create a user with a home directory on the targeted servers.
[create_user_playbook.yaml](create_user_playbook.yaml) 
3. Execute the ansible playbook using the inventory file to apply the user creation changes on the servers.
command : `ansible-playbook -i inventory create_user_playbook.yaml`
4. Connect to target servers and check the users name
    - connect to server
    - pass command to switch to root user -- > sudo su
    - pass command to check user -- > getent passwd
    - switch to the created user and you can perform any task further.

### 3.How to create playbook file to install MySQL server & enable it.
1. Create the playbook file
command : nano mysql_playbook.yaml
2. Write an ansible playbook(YAML file) to install MySQL server & enable it.
[mysql_playbook.yaml](mysql_playbook.yaml)
3. Execute the ansible playbook
command : `ansible-playbook -i inventory mysql_playbook.yaml`
4. Connect to target servers and check mysql version, mysql status.
5. To work on SQL go for command -- > `sudo mysql -u root -p`
6. Enter password as root & log into mysql server to execute queries.




## Adhoc commands

Ansible adhoc commands are one line command that is used to run from terminal to perform one time task or quick task on one or more servers.

These are used to go for one time actions and not long automation workflows.
Ex : `Install package, start service, give permission, change group, ping servers etc`

Syntax :
`ansible <pattern> -i inventory -m <module> -a "<arguments/moduleoptions>"`
- `<pattern>`:Group_name specified in inventory.
- `<module>`: Unit of code that performs a specific task.
- `<arguments/moduleoptions>`: Actual task instructions.


#### example:
Make sure to create inventory file to target servers.
    
1. To change file's user permission to read and write.
    - Create file(a.txt) in target servers then pass the command
    - `ansible servers -i inventory -m ansible.builtin.file -a "dest=/home/ubuntu/a.txt mode=600"`

2. To change file's owner name, group name & file permission .
    - Create group in target servers then pass the command
    - To provide root privileges provide -- become flag
    - `ansible servers -i inventory -m ansible.builtin.file -a "dest=/home/ubuntu/a.txt mode=660 owner=ubuntu group=DE_group" -- become`
3. To create directory(sample_dir) & change permission while creating directory in target servers.
    - `ansible servers -i inventory -m ansible.builtin.file -a "dest=/home/ubuntu/sample_dir mode=700 owner=ubuntu group=ubuntu state=directory" -- become`
4. To install software of specific version without updating the packages in target servers.
    - `ansible servers -i inventory -m ansible.builtin.apt -a "name=openidk-17-idk jdk state=present" -- become`
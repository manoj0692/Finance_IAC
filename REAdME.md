# Finance_IAC(Infrastructure As a Code)
Mini Finance Website Deployment Automatically  with Vagrant provisioning
# Mini Finance  Website Deployment with Vagrant
This Vagrantfile is designed to automatically provision a virtual machine with a web server (Apache HTTP Server) and deploy a mini-finance website. The provisioning process is handled using a shell script embedded in the Vagrantfile.


## 📋 Prerequisites
 Tool are Required to be installed on host machine:
- Vagrant (VM Automation tool) 
- Oracle Virtual Box (hypervisor)
- Internet connection (to download base box and website templates)
- Git bash (CLI(Command line Interface) in Windows which let us use Unix/Linux like commands)

## Features

The provisioning part of VM performs the following tasks automatically:

1. Installs required packages:
   - Apache HTTP Server (`httpd`)
   - `wget`, `unzip`, and `vim`
2. Starts and enables the Apache HTTP Server.
3. Downloads a sample website template from [Tooplate](https://www.tooplate.com/).
4. Extracts and deploys the website files to the Apache web server's root directory (`/var/www/html/`).
5. Cleans up temporary files after deployment.

## 🚀 Setup Instructions

### 1️⃣ Start the Virtual Machine
```bash
vagrant up
```

## 🌐 Access the Websites
- **Mini Finance:** [http://192.168.56.28/](http://192.168.56.28/)


## 🛑 Stopping and Removing the VM
Stop the VM:
```bash
vagrant halt
```
Destroy the VM:
```bash
vagrant destroy
```




We will soon support enhanced Ubuntu VMs for Hyper-V through our [VM gallery](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/quick-create-virtual-machine). Alternatively, you can achieve a similar experience to what you will find in the VM gallery by manually installing and configuring your own VM with the scripts found in this repo.

### Prerequisites

You need to be on Windows 10 April 2018 update (1803) or later.

## Ubuntu 18.04
Please make sure you have an Ubuntu **Desktop** image. These steps will not work for Server-based images.

### Set up an Enhanced Session Mode Linux VM

From a clean install of an Ubuntu 18.04 image, issue the following commands in a terminal:

`sudo apt-get install curl`  
`sudo curl -O https://raw.githubusercontent.com/Microsoft/linux-vm-tools/master/ubuntu/18.04/install.sh`  
`sudo chmod +x install.sh`  
`sudo ./install.sh`  

After you’ve run your scripts, shut down your VM. On your host machine in a powershell prompt, execute this command:

`Set-VM -VMName <your_vm_name>  -EnhancedSessionTransportType HvSocket`

Start your virtual machine and connect. You will be greeted with a connection prompt windows that asks for a screen resolution--this will indicate that everything is installed correctly.
![connect window prompt](https://github.com/Microsoft/linux-vm-tools/blob/master/wiki/media/connectPrompt.PNG)


This will take you to an xorg login. This indicates that you've successfully brokered a connection and that the xrdp service is running. Login to begin your session.

_NOTE: Enabling auto-login for your Ubuntu user causes an issue that will block enhanced mode from successfully connecting. Please ensure auto-login is DISABLED._

![xorg login](https://github.com/Microsoft/linux-vm-tools/blob/master/wiki/media/xorglogin.PNG)



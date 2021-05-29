# Installing Sigsegv extension on Windows with WSL
**Warning!** TF2 Servers run via WSL can only be accessed by the local Windows machine. If you want the server to be accessible from the internet, use virtualization software instead (such as VirtualBox)

Based on guides: 
https://docs.microsoft.com/en-us/windows/wsl/install-win10
https://wiki.teamfortress.com/wiki/Linux_dedicated_server

Open PowerShell as administrator, then execute those commands
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
Now restart your PC. After that, execute another PowerShell command 
```
wsl --set-default-version  2
echo [wsl2] memory=2GB > $env:USERPROFILE/.wslconfig
```
Open Microsoft Store and install Ubuntu.
Launch Ubuntu from start menu. Fill in username and password info when asked. Install required packages by entering those commands into the window:
```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt install lib32z1 libncurses5:i386 libbz2-1.0:i386 lib32gcc1 lib32stdc++6 libtinfo5:i386 libcurl3-gnutls:i386 steamcmd
```
You will be asked to accept a license, press tab to move to the ok button, then enter to accept it

This will install and update server in ~/hlserver/hlserver:
```
mkdir ~/hlserver
cd ~/hlserver
steamcmd +login anonymous +force_install_dir ./hlserver +app_update 232250 +quit
```
You can browse server files in windows explorer with this Ubuntu command:
```
explorer.exe ~/hlserver/hlserver
```
Unpack all sigsegv archive contents into tf directory

If you have an existing windows server installation you can copy server files here. Do note that you would need to install a linux version of sourcemod and mm: source.

Create a server starting file in Ubuntu shell:
```
echo "#!/bin/sh" > ~/startserver.sh
echo "~/hlserver/hlserver/srcds_run -console -game tf -ip 0.0.0.0 +sv_pure 1 +randommap +maxplayers 24" >> ~/startserver.sh
chmod u+x ~/startserver.sh
```
Run server in Ubuntu shell:
```
~/startserver.sh
```
Or, to run a server from windows CMD / PowerShell:
```
wsl ~/startserver.sh
```

You should check your linux server IP with a command executed in PowerShell. IP will change with every system reset:
```
wsl hostname -I
```
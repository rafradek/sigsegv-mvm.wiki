# Installing Sigsegv extension on Windows with WSL

# Easy installation script
Right click this link and select save link as:
https://raw.githubusercontent.com/rafradek/sigsegv-mvm/master/windows_install_wsl.bat

Run the bat file and follow instructions printed in console

# Manual installation
Based on guides: 
https://docs.microsoft.com/en-us/windows/wsl/install-win10
https://wiki.teamfortress.com/wiki/Linux_dedicated_server

Open PowerShell as administrator, then execute those commands
```
echo [wsl2] memory=2GB > $env:USERPROFILE/.wslconfig
wsl --install -d ubuntu
```
Now restart your PC. After that, execute another PowerShell command 
```
wsl --set-default-version  2
```
Launch Ubuntu from start menu. Fill in username and password info when asked. Install required packages by entering those commands into the window:
```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt install lib32z1 libncurses5:i386 libbz2-1.0:i386 lib32gcc1 lib32stdc++6 libtinfo5:i386 libcurl3-gnutls:i386
sudo ufw disable
```
This will install and update server in ~/hlserver/hlserver:
```
mkdir ~/hlserver
cd ~/hlserver
wget https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz
tar zxf steamcmd_linux.tar.gz 
./steamcmd.sh +login anonymous +force_install_dir ./hlserver +app_update 232250 +quit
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
echo "~/hlserver/hlserver/srcds_run +map bigrock +maxplayers 32" >> ~/startserver.sh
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

You should check your linux server IP with a command executed in PowerShell. You can use this IP to connect to your server from this Windows PC. IP will change with every system reset:
```
wsl hostname -I
```

The section below tells how to connect to the server using your LAN or public IP if available

You can make the server autostart by adding a scheduled task in Task Scheduler, on login condition, running wsl as a program with ~/startserver.sh as an argument.

# Make server accessible from the Internet and the local network
Download a program named [sudppipe](http://aluigi.altervista.org/mytoolz/sudppipe.zip) (The browser may mark this file as unsafe so you might have to right click and select Save link As)

Unpack the downloaded archive, then create tf2portpipe.bat file in the unpacked directory alongside sudppipe.exe. Replace port value with your own server port. The port should not be in use by any other program (TF2 client often binds to port 27015).
```
@ECHO off

SET port=27015

FOR /F "tokens=* USEBACKQ" %%F IN (`wsl hostname -I`) DO (
SET ip=%%F
)
%~dp0/sudppipe.exe -q -b 0.0.0.0 %ip% %port% %port%
```
Run the bat file. If you wish to get rid of the console window, add a run on system startup scheduled task, with run whether user is logged on or not option, launching this script file as a program.
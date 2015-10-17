This is the main batch file. Run this.  
This is intended to be ran in Windows 7, 8, 8.1, or 10, as Administrator.

## The file in detail, in order(excluding comments):  
1. `@echo off`  
This is run to ensure that the command doesn't show up/get echoed into the command prompt.  
2. `cls`  
This is run to clear the trace of the last command.  
3. `echo This works best with a fresh install.`  
This is run to let the user know this script works best with a fresh Windows install.  
4. `echo Have you right clicked the file and clicked "Run As Administrator?" Have you run this script as administrator another way?`  
This is run to tell the user that this batch file needs to be run as an administrator to work.  
5. `echo If not, exit this script. Otherwise, press enter.`  
This lets the user know that he/she can exit if he needs/wants to. If the user doesn't need/want to exit, the user knows that he can continue.  
6. `pause`  
This allows the user to continue, or exit.  
7. `echo Chocolatey, a package(program) manager, will be installed.`  
This lets the user know that Chocolatey, a package manager similar to apt-get or pacman, will be installed.  
8. `echo Is this okay with you?`  
This is run to assure the user that he can stop if he doesn't want to continue.  
9. `echo If not, exit this script. Otherwise, press enter.`  
This is run to let the user know that this script can be exited out of.  
10. `pause`  
This is run to let the user stop or continue.  
11. `@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin`  
This is run to install Chocolatey.  
12. `choco install chocolateygui -y`  
This is run to have an easy package installer/updater/manager.  
13. `choco install sudo -y`  
This is run to add sudo, so administrative tasks don't need to be run from an administrative shell.  
14. `choco install wget -y`  
This is run to have a command prompt downloader.  
15. `choco install win-xkill -y`  
This is run to be able to kill off a window with a command and click.  
16. `choco install notepadplusplus.install -y`  
This is run to have a decent graphical text editor.  
17. `choco install nano -y`  
This is run to have a familiar command prompt text editor.  
18. `choco install vim -y`  
This is run to have another familiar command prompt text editor.  
19. `choco install 7zip.install -y`  
This is run to have a dedicated archive manager.  
20. `choco install vlc -y`  
This is run to have an alternative media player.  
21. `choco install 7zip.commandline -y`  
This is run to have a command prompt archive manager.  
22. `choco install libreoffice -y`  
This is run to have a familiar office suite.  
23. `choco install python -y`  
This is run to be able to run a familiar scripting/programming language.
24. `choco install putty -y`  
This is run to have an SSH client.  
25. `choco install cygwin -y`  
This is run to have a suite of tools providing a Linux look and feel.  
26. `choco install cyg-get -y`  
This is run to be able to get cygwin packages and their dependencies.
Chocolatey is a **package manager**, just like apt-get, yum, or pacman.  
Windows-transformer uses it heavily.
It is a command prompt/Powershell tool, but there is a GUI, that this script installs.

## How to use it from the command prompt/Powershell  
* `choco install <package>`  
This is used to install a package. You can also install multiple packages if you put all of their names separated by spaces in the `<package>` area.  
* `choco uninstall <package>`  
This is used to uninstall a package. You can also uninstall multiple packages if you put all of their names separated by spaces in the `<package>` area.  
* `cup <package>` or `choco upgrade <package>`  
This is used to update a package. You can also update every package available by using `all` in the `<package>` area.  
* `choco list <term>` or `choco search <term>`  
This gives you a list of the packages available that involves the term on Chocolatey. Just typing `choco list` or `choco search` will spew out a lot of names as the list of packages is **massive**.  
* `choco -help`  
This gives you commands, switches, and other information about using Chocolatey.  
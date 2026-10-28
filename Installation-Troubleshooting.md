## Installation

**I: Installation process is stalling when running `./scripts/install_moseq2_app.sh`.**  
*S: If GitHub is stalling when trying to clone MoSeq repos, run `git pull` before the installation command.*

***

**Q: I am using Windows 10 with WSL but I am not able to install MoSeq?**

A: Make sure you have WSL VERSION 2. You can check your version in Command Prompt by running
```bash
wsl --list --verbose
```
***
**Q: I have WSL VERSION 1 and I have trouble upgrading to WSL2. What do I do?**
A: This solution is provided by our user. Thanks, Inis!

Step 1: Enable the Virtual Machine Platform Windows feature and ensure virtualization is enabled in the BIOS. Check out [this link](https://www.configserverfirewall.com/windows-10/please-enable-the-virtual-machine-platform-windows-feature-and-ensure-virtualization-is-enabled-in-the-bios/) for more information.

Step 2: In Command Prompt run 

```bash
wsl --set-default-version 2 #set the default wsl to version 2
wsl --set-version Ubuntu 2 #ensure ubuntu is using it...no need to 
specify which ubuntu is currently had 
wsl --list --verbose # check if Ubuntu is indeed running on wsl 2
```
Check out [this link](https://winaero.com/set-linux-distro-version-to-wsl-1-or-wsl-2-in-windows-10/#:~:text=1%20Open%20PowerShell%20as%20Administrator.%202%20To%20set,e.g.%20for%20Ubuntu%20run%3A%20wsl%20--set-version%20Ubuntu%201.) for more information.
***

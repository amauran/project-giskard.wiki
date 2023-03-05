# 2023-03-04

## Starting status
* an older MSi laptop with Windows 10, with both NVIDIA and Intel graphics cards
* Visual Studio Code had already been installed, with some version of WSL, and Robot Framework plugin
* Python was installed both on the Windows side as well as the Linux side on WSL
* Windows Terminal already installed (Powershell, Ubuntu)

## Clean up
* Uninstalled Ubuntu from Windows before removing WSL
  - go to Start Menu, Settings, Apps & Features
  - click on app
  - choose uninstall

* Removed WSL feature (for cleaner setup and to learn how to install it later)
  - go to Start Menu, Settings, Apps & Features
  - sidebar on the right, choose Programs and Features
  - that takes you to Control Panel\Programs\Programs and Features
  - on the left choose 'Turn Windows features on or off'
  - that opens a new window with checkboxes
  - find 'Windows Subsystem for Linux', uncheck the box, and click save

## Updates and installations
* Updated the BIOS to a slightly newer version
* Updated Intel Firmware
* Updated Dragon Center (MSi's own control panel)
* Installed Intel Driver & Support Assistant
  - updated any Intel drivers possible
* Updated the NVIDIA driver (Game Ready version) through GeForce Experience
* NOTE: later we checked that both the Intel and NVIDIA drivers should support WSL innately

* Updated Windows -_-

* Re-installed WSL
  - open Terminal, open a Powershell window as admin
  - enter command `wsl --install` (only works if WSL is not installed at all)
    - this will install WSL, which will then by default install Ubuntu
    - To change the distribution installed use command `wsl --install -d <Distribution Name>`

* Updated Ubuntu
  - open Terminal, open Ubuntu window
  - enter command `sudo apt update` (this will find info on available updates)
  - enter command `sudo apt upgrade` (this will actually install the updates)
  - this can also be done with `sudo apt update && sudo apt upgrade -y` (performs both, but only performs upgrade if update succeeds)

## Checks
  - Installed and ran 'xeyes' for Ubuntu to check that graphics really work with WSL on this setup
    - open Terminal, open Ubuntu window
    - enter command `apt-get install x11-apps`
    - enter command `xeyes` to run the program
    - It worked!!! ^_^
 

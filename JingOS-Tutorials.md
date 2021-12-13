# How to install JingPad Android App Support(JAAS) Environment on JingPad A1

## Description
The Packages of Android App Support (JAAS) has been integrated into the OS. However, you still need to use the following commands to install the environment. Do not install other android containers if you wish to test JAAS.

`sudo apt-get install android-compatible-env`
`sudo apt-get install japm`

## Other Important Commands
1. Uninstall Android Apps
`sudo japm uninstall <package name>`
2. List Android Apps
`sudo japm list -a`
3. Purge Android App Support 
`sudo apt purge android-compatible-env`

# How to factory reset your device 
## Force your device to shut down 
Hold the power button for at least 15 seconds. During this process, your device may reboot once before completely shut down.
## Factory Reset
### If you can boot into the system
1. Go to "Settings"
2. Go to "System & Update"
3. Select "Factory Settings"
### If you cannot get into the system 
1. Click the "Power" button then the "Volume Down" button
2. Release both of the buttons as soon as the JingPad logo appears
3. Use the "Volume -" button to select factory reset
4. Click the "Power" button to proceed with the process. 


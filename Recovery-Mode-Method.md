# Explanation
The way this method of admin works is quite simple. MacOS stores whether or not the computer has gone through setup in a file called ```.AppleSetupDone```. Normally, this file is protected based on system protections. However; in recovery mode, the user is free to delete the file. After the file is deleted, the computer acts as if it is brand new out of the box. While creating a "new" user account, that account is given admin. However, this process isn't entirely easy. If you connect to wifi at any point during setup, it will kick you out. This means the user can either be at APS and ignore the certificate for APS every time it pops up, or do it somewhere there is no wifi. Once the new user is created, it's as simple as making the old user admin and deleting the "new" user. 

# Potential Downsides
* The new user must be named the **same** as the old user, otherwise, the system's storage drive will get renamed, alerting the county
* Potentially easier to detect, however if you are careful, it should be just as hard to detect

# Tutorial
**Read the tutorial FULLY before attempting**
1. Shut down your computer.
2. Turn on your computer, and hold the button until the ```Continue holding for startup options``` text appears 
3. Once the text says ```Loading startup options```, let go of the button and wait for the 2 options to appear
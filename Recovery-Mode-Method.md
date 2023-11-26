## APS Macbooks are being reimaged the week of 11/26/23, there is no avoiding this, and all admin keys will be wiped. This guide no longer works. 
**IF YOUR MACBOOK HAS BEEN REIMAGED RECENTLY OR IS NEW, THIS METHOD WILL NO LONGER WORK**

**TRY TO _AVOID_ GETTING YOUR LAPTOP REIMAGED IN ORDER TO KEEP YOUR ADMIN**

# Explanation
The way this method of admin works is quite simple. MacOS stores whether or not the computer has gone through setup in a file called ```.AppleSetupDone```. Normally, this file is protected based on system protections. However; in recovery mode, the user is free to delete the file. After the file is deleted, the computer acts as if it is brand new out of the box. While creating a "new" user account, that account is given admin. However, this process isn't entirely easy. If you connect to wifi at any point during setup, it will kick you out. This means the user can either be at APS and ignore the certificate for APS every time it pops up, or do it somewhere there is no wifi. Once the new user is created, it's as simple as making the old user admin and deleting the "new" user. 

# Potential Downsides
* The new user must be named the **same** as the old user, otherwise, the system's storage drive will get renamed, alerting the county
* You must manually enter your username when logging in, as opposed to selecting it
* Potentially easier to detect, however if you are careful, it should be just as hard to detect

# Tutorial
**Read the tutorial FULLY before attempting**
**Before Starting, you must either be connected to APS wifi or have no wifi whatsoever**

**If you are doing this on APS wifi, do NOT accept the certificate that pops up during setup**
1. Shut down your computer.
2. Turn on your computer, and hold the button until the ```Continue holding for startup options``` text appears
<img src="https://user-images.githubusercontent.com/95059006/231614195-02130aeb-3331-4c79-b40f-f0a3a0e08288.png" width="512">
                                                                                              
3. Once the text says ```Loading startup options```, let go of the button and wait for the 2 options to appear
4. Click on the ```Options``` icon and then press ``continue``
<img src="https://user-images.githubusercontent.com/95059006/231614234-633f3088-c88a-4aaf-86fd-aed25d80246e.png" width="512">

5. Wait for the computer to boot
6. Once in Recovery Mode, navigate to the top menu bar and click ```Utilities``` 
<img src="https://user-images.githubusercontent.com/95059006/231614270-2cdc63c0-4765-4de8-bfa8-da290f6c208f.png" width="512">

7. Click ```Terminal```
<img src="https://user-images.githubusercontent.com/95059006/231614290-58541ad7-3d35-4094-8a5e-67eb26c01a19.png" width="512">

8. In the terminal window type ```rm "/Volumes/Macintosh HD/var/db/.AppleSetupDone"``` 
<img src="https://user-images.githubusercontent.com/95059006/231614343-ceeddc7c-7288-4468-88da-2af55fdddebb.png" width="512">

> This needs to be **IDENTICAL** to the text above, otherwise, you risk deleting the WRONG file
9. Press enter once completed. If no error message shows, the command was entered properly 
10. Restart the computer
11. It should boot into a ```Select Your Country Or Region``` screen. If that is not showing, follow the previous steps again
<img src="https://user-images.githubusercontent.com/95059006/231614378-8cd03353-ae52-47c0-9307-296cd9befc15.png" width="512">

12. Select ```United States``` and press continue
13. On the next screen press ```Not now```
14. On the wifi select screen, press the ```Other Network Options``` text at the bottom left
<img src="https://user-images.githubusercontent.com/95059006/231614754-6a3151b1-cbfd-4770-a62d-d5652e717923.png" width="512">

15. Select ```My computer does not connect to the Internet``` and press continue
<img src="https://user-images.githubusercontent.com/95059006/231614784-bb8edd00-e726-43ba-935c-637eb2992a53.png" width="512">

16. Press ```Continue``` again on the popup
<img src="https://user-images.githubusercontent.com/95059006/231614811-dddc08d4-2f9f-4a2c-9210-b23b77cc8901.png" width="512">

17. Continue on the Privacy and Security page
18. Press ```Not Now``` on the Migration Assistant window
19. Agree to the Terms and Conditions
**These next steps are VERY important, follow carefully**
20. For both the ```Full name``` field and the ```Account name``` field, type the same thing: ```STUDENTID-student-SerialNumber``` replacing STUDENTID for your Student ID, and SerialNumber with your computers Serial Number
21. To find your serial number, look at the bottom of the laptop and find where it says "serial", it will be towards the top of the Macbook
22. Set a password that is random and you won't forget Eg. 12345
23. AFTER VERIFYING CAREFULLY THAT THE ENTERED INFO IS CORRECT, Press continue (Please note that the student id and serial number here are NOT mine)
<img src="https://user-images.githubusercontent.com/95059006/231614843-c0638beb-93d6-4da6-a0ec-d0db5f54a0a4.png" width="512">

24. Press continue on the ```Location Services``` popup
25. Press ```Set Up Later``` for Screen Time
26. Enable Siri
27. Skip Hey Siri setup
28. SKIP Touch ID setup
29. Press Continue
30. Once on the desktop, congratulations! You are close to Admin Privileges
31. Open ```System Preferences```
<img src="https://user-images.githubusercontent.com/95059006/231614954-72ba7ff3-1e2c-4fd9-bd9f-4eb0de6f00a0.png" width="512">

32. Navigate to ```Users & Groups```
<img src="https://user-images.githubusercontent.com/95059006/231614979-457fd24f-fd4d-451c-8807-a12382d37458.png" width="512">

33. Click on the lock to make changes, and enter the password for the account you just created
<img src="https://user-images.githubusercontent.com/95059006/231614998-2b78ec1e-aabb-4447-b67e-3113fc011272.png" width="512">

34. In the ```Other Users``` popup, select your user
35. Check ```Allow user to administer this computer```
<img src="https://user-images.githubusercontent.com/95059006/231615026-b83caf34-7cc8-460f-b2a8-9faaca4414f9.png" width="512">

36. It will prompt for a restart, do it
You've gotten admin on your normal account! Now, before you are done, you must delete the account you created.
37. On the login screen, type your Student ID and password for your old account
38. Open ```System Preferences``` and Navigate to ```Users & Groups```
39. Click on the lock to make changes, and enter your CURRENT account password
40. Delete the other users account by pressing the minus button
41. Select ```Delete the home folder``` and Delete the user
<img src="https://user-images.githubusercontent.com/95059006/231615063-d431925a-9fea-4eb1-ac2c-bed7e683f690.png" width="512">



You did it! You now have admin privileges on your system. Other items in this wiki demonstrate what you can do with this newfound privilege.
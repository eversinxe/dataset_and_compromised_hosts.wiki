## Step One
- Head into Control Panel and go into the _Programs and features_ tab.
- <img width="788" alt="Screen Shot 2022-02-21 at 10 52 57 PM" src="https://user-images.githubusercontent.com/45649109/155060222-8e0419ce-cff4-4237-a192-211a7823ad49.png">
- On the left-hand side of the window, find and select ‘Turn Windows Features On or Off‘. This will open a new, smaller window.
- Locate and expand Internet Information Services by clicking the small plus sign next to it, then do the same with FTP Server.
- Click the checkbox beside FTP Extensibility then do the same with Web Management Tools just below.
- Click on the OK button and allow Windows to install the feature. Once this is complete, click the close button.
- <img width="428" alt="Screen Shot 2022-02-21 at 10 57 19 PM" src="https://user-images.githubusercontent.com/45649109/155060511-d1e5959e-1f21-4884-9184-c67b41505e2c.png">


## Step Two
- Open your Control Panel again, then locate and select System and Security.
- Click on “Administrative Tools” which should open in a new window.
- Locate Internet Information Services Manager and double-click this option.
- <img width="794" alt="Screen Shot 2022-02-21 at 10 59 46 PM" src="https://user-images.githubusercontent.com/45649109/155060727-e0db9876-8ca5-4b36-b9fc-8ca31a2f84af.png">
- On the left-hand side of the new window that opens, under the Connections menu, locate and expand your computer’s designation by clicking the small arrow next to it.
- In the revealed menu, right-click on Sites and select Add FTP Site.
- You will be prompted to give your new FTP site a name, and to choose a physical file path for files to move through. You can choose an existing folder, or make a new one using the ellipsis button next to the text box. Click Next once finished.
- In the window that follows, leave all the settings as their defaults except for SSL, which you can change to No SSL. However, if you are planning on using your FTP server for sensitive data, you should set up SSL for added
 security. Click the Next button.
- Under Authentication, select Basic, then select Specified Users under Authorization and enter either your username for your computer, or the email address associated with your Windows 10 account. Finally, check off both Read and Write, and click Finish.
- <img width="645" alt="Screen Shot 2022-02-21 at 11 03 06 PM" src="https://user-images.githubusercontent.com/45649109/155061112-a2b3d73f-fee5-4925-8ff9-9732b6fcabfb.png">


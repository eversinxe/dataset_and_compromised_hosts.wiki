This page will walk you through the step1.ps1 code that I created to aid in the authenticity of the Mespinoza Ransomware emulation.


### - Creating List of Files from Compromised Host
![PYSA2](https://user-images.githubusercontent.com/55901367/160672851-b5ef4cbc-a58d-4824-bc1a-1e169d0afb93.PNG)

Above is a snippet of the Threat Intelligence Report that the step1.ps1 pertains to. This explains that the purpose of this file is to create a list of files, encrypt them, and pass them off the step2.ps1 as a parameter

![PYSA1](https://user-images.githubusercontent.com/55901367/160672742-0c95b8ba-f760-4b1d-93d8-f6297121be4a.PNG)

Above is a part of the code that I created that attempts to simulates that. It will go through the C:\ drive and grab all the .txt files that it has the permissions for and save them to a file called "AllFiles.txt". When talking with Duane, he explained that it would be better if the coded didn't encrypt the files in "AllFiles.txt" due to the fact that after the attack the hosts will be imaged and used by others to hone their vulnerability seeking skills.

*** 
### - Moving and Renaming Powershell.exe
![PYSA3](https://user-images.githubusercontent.com/55901367/160676355-68a9ae01-7fde-4b09-b4ea-9de48032f1e6.PNG)

This shows that step1.ps1 is supposed to take powershell.exe move it to a different directory and then change its name

![PYSA4](https://user-images.githubusercontent.com/55901367/160674838-d0cf6e7c-9bdc-473a-b494-a01e36ec7a55.PNG)

In my code you can see that I used the Get-Random command to generate a random number to name the powershell.exe file along with the random string of characters. This gets stored in the $nName variable to be used in the next step. It both moves the powershell.exe file to the \Users\Public file and renames it all in one step (credit to Duane for that trick, I originally had it in two different steps).
***
### - Creating Step2.ps1


![PYSA5](https://user-images.githubusercontent.com/55901367/160676634-4507e36d-fc50-4d9b-9b57-e5a7a51ca963.PNG)

This snippet show that step1.ps1 creates step2.ps1 and then runs it.

![PYSA6](https://user-images.githubusercontent.com/55901367/160676922-1f646bce-67a4-4fd8-ae83-1e1600b3f9bc.PNG)

This is where the bulk of the code is focused. In the first chunk, I initialized the variable "file" to hold the file path of the step2.ps1. In addition I initialized to other variable as themselves. I did this because when attempting to output the actual string "$filePath" and "$allFiles" it won't work. It will copy what the variable represents which was nothing at the time, thus why I had to initialize those variables as a string that matches the variable itself.

The second chunk of code in this image shows the code that will be output to the step2.ps1 file. I had to add the strings line by line otherwise when they showed up in the file they would all be in one line and it messed up the code from working correctly.

In the third chunk the variable $steps, that is holding the code for step2.ps1, is being output to the file path of the step2.ps1 file.

In the first part of the this code it mentions that the file with all the .txt's that were collected is passed off as a parameter of step2.ps1. This fourth chunk attempts to emulate just that. The $params variable holds the file path of the renamed powershell.exe file and the file path to the allFiles.txt file.

This last bit just calls on the step2.ps1 file and gives it the parameters for it to run properly.
***

### - Looking at Step2.ps1

 
![PYSA8](https://user-images.githubusercontent.com/55901367/160679293-1fe179db-6375-46c5-99f9-1bd7b9a9b512.PNG)

This last instruction tells us that step2.ps1 will delete the renamed powershell.exe.

![PYSA7](https://user-images.githubusercontent.com/55901367/160679202-d32fcf87-5f3b-4b6c-b51c-8aa4bb08a60f.PNG)

Looking more closely at the step2.ps1 we can see that it first takes in the file path of the renamed powershell.exe file and the file path of the allFiles.txt file. Since, as mentioned above, we are not actually encrypting the files I just had the script print them out. Then using the $filePath variable, it deletes the powershell.exe file.

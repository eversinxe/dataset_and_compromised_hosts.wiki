### Installation
***

> sudo apt install python-pip

Use "pip -V" to find the version you are using

> git clone https://github.com/mitre/caldera.git --recursive

This will clone the caldera repository

> pip3 install -r requirements.txt

This will install the requirements.txt for Caldera to work

> python3 server.py --insecure

This will start the server that can be access from going to the web browser and searching for "localhost:8888" 

The default log in is admin/admin

### Deploying First Agent
***

Start the caldera server using the above command and navigate to it on the web browser

Once you log in on the left side there will be a button that says "agents"

Click on that then click on "Deploy an agent"

Choose the Default agent

Then select the OS of the target computer, in my case it was Windows

Then there will be a box in which to put the IP address of the attacking box that is hosting caldera

Once this is done you have to copy the code 

You must now navigate to the victim computer using RDP I used [[Remmina]] to connect to the target computer

Once there open up "PowerShell ISE" as an admin and paste the code in the script box

run the script and wait a bit for it to finish

Once its done you should be able to see that it connected back to the caldera host computer under the agents tab and it should be "alive, trusted"

### Creating a custom ability
***

First run the code on the victim system first to make sure it works the code can be found from https://docs.google.com/document/d/1wvIqOVCpvhxgDQOw9DXJuiM8I2aW6UW3DkzaslKqKH4/edit (all the way at the bottom the "Setting Legal Warning abilities Text")

That code can be tested by rdping to the victim computer and running it in PowerShell ISE

Once that code is ran the Message should pop up when the computer is shutting down or when you log on

In the code there will be text in between quotes those wont be necessary because well will get caldera to do that for us, so you can delete those from the code

To start the creation of a new ability, on caldera go to abilities > Deploy an agent > Create an ability

Then you need to give it a name and description

The rest of the information (tactic, tactic ID, technique name) will be extracted from the Threat intel report

Then choose which platform you want it to run on (be sure to change the executor depending on how you want the code to be executed, cmd, powershell, etc.) and paste your code in the command section 

Lastly give it a proper timeout

If done correctly you should be able to find it by searching for it in the abilities tab

### Creating an adversary
***

Click on "+ New" and fill in the Name and Description fields

Once it is created you will want to add abilities to it

Click "+ Add Ability" and you can search for the abilities that you have created or other ones that are default on caldera

Then click "Save and Add" when you found the desired ability

You can add as much abilities as you desire just make sure to save the profile otherwise your adversary will lose all the abilities that are not saved

In addition you can change the order in which your abilities will operate but dragging them up or down

### Creating an operation
***

When you have all your abilities in your adversary you are ready to create an operation

Go to the operations tab and click "Create Operation"

Give it a name and the adversary you wish to perform

The "Fact Source" you can leave on basic

If you wish you can use the "Auto close operation" setting in "Advanced"

When you are finished click start and the operation will commence you will be able to see each ability happen and if they successfully work

I ran into a problem where one of my abilities kept getting skipped over, I deleted the ability and remade it and added it back to the adversary and that fixed the problem














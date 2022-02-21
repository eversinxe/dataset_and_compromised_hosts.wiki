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

Start the caldera server using the above command and navigate to it on the web browser

Once you log in on the left side there will be a button that says "agents"

Click on that then click on "Deploy an agent"

Choose the Default agent

Then select the OS of the target computer, in my case it was Windows

Then there will be a box in which to put the IP address of the attacking box that is hosting caldera

once this is done you have to copy the code 

You must now navigate to the victim computer using RDP I used [[Remmina]] to connect to the target computer

Once there open up "PowerShell ISE" as an admin and paste the code in the script box

run the script and wait a bit for it to finish

Once its done you should be able to see that it connected back to the caldera host computer and it should be "alive, trusted"


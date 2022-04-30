This page will contain information on the Pay2Key Ransomware that has been gathered for Threat Intelligence Reports and The plan to execute the attack.


Things to look in to regarding the Pay2Key Ransomware: https://research.checkpoint.com/2020/ransomware-alert-pay2key/ 

- psexec
- ConnectPC.exe
- [Colbalt.Client.exe](https://github.com/eversinxe/dataset_and_compromised_hosts/blob/main/Cobalt.Client.exe)(Pay2Key Ransomware)
- Config.ini *Configuration file that specifies "Server" and "Port"
	- " [Config]

	    Server = [internal IP address]

	    Port = 5050"

			The ransomware has a parameter called "--config [path]" 

			the file path to the config file would be used as the parameter

			to specify the IP and Port number

- Ransomware was executed from: C:\ Windows\ Temp\ [organization-name]tmp\ Cobalt.Client.exe
- Uses third party libraries "Boost"
- Used message handler
- Defaults to encrypting files to .enc files
- The ransomware was updated to remove the files that were created by the attacker and then restart the machine
- Ransomware may not encrypt offline


### Plan:


#### Setup

Create Cobalt.Client.exe on Linux machine using ps2exe(program that compiles PowerShell scripts to executables)

On a Windows System, download psexec and the Cobalt.Client.exe file

Executing Attack:

1. From the Linux system, use Remmina to RDP to the Windows Machine. 

2. Use psexec to login to another windows machine (on the same network as the proxy machine). This will emulate the lateral movement.

3. Then on the proxy Windows machine, use psexec to execute the Cobalt.Client.exe file on the other Windows system(s). 

#### Cobalt.Client.exe

![image](https://github.com/eversinxe/dataset_and_compromised_hosts/blob/068e78913edde96c18e8b360f977f304214daefb/pay2key.PNG)

### Outcome 

I had to do a lot of research on how to get the psexec to work correctly. I saw a ton of troubleshooting to fix it, I seemingly tried everything under the sun to get it work to no avail.

However I was able to get the ransomware file to temporarily exist on the system by using:

        psexec \\IP_ADDRESS -c "C:\File\Path\To\Ransomware\file" 

Then it would be stuck and I wouldn't be able to interact with it because if I did the ransomware file would delete itself from the system.

So I had to open another cmd and run:

        psexec \\IP_ADDRESS -i -u USERNAME -p PASSWORD cmd

to open a cmd on the remote host and navigate to the file path of the ransomware file and execute it

Unfortunately something happened in transit that cause the file to no operate correctly. It would create the message on the Desktop but it would no change the file extensions in the documents folder. I am not sure why, because I have used that same file in the past on other systems and it worked like a charm.

Update: this issue was cause by Windows defender, once the command to turn it off was added to the code it worked as intended.

If you continue to have problems, check out the links below. They offered possible solutions for why psexec might not be working correctly.

https://www.lifewire.com/disable-uac-in-windows-10-5113191 

https://www.brandonmartinez.com/2013/04/24/resolve-access-is-denied-using-psexec-with-a-local-admin-account/
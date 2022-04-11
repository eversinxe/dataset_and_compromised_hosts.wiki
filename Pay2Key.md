This page will contain information on the Pay2Key Ransomware that has been gathered for Threat Intelligence Reports and The plan to execute the attack.


Things to look in to regarding the Pay2Key Ransomware: https://research.checkpoint.com/2020/ransomware-alert-pay2key/ 

- psexec.exe
- ConnectPC.exe
- Cobalt.Client.exe (Pay2Key Ransomware)
- Config.ini *Configuration file that specifies "Server" and "Port"
	- " [Config]

	    Server = [internal IP address]

	    Port = 5050"

			The ransomware has a parameter called "--config [path]" 

			the file path to the config file would be used as the parameter

			to specify the IP and Port number

- Ransomware was executed from: C:\Windows\Temp\[organization-name]tmp\Cobalt.Client.exe
- Uses third party libraries "Boost"
- Used message handler
- Defaults to encrypting files to .enc files
- The ransomware was updated to remove the files that were created by the attacker and then restart the machine
- Ransomware may not encrypt offline


### Plan:


#### Setup

Create Cobalt.Client.exe on Linux machine using p2exe(program that compiles PowerShell scripts to executables)

On a Windows System, download psexec and the Cobalt.Client.exe file

Executing Attack:

1. From the Linux system, use Remmina to RDP to the Windows Machine. 

2. Use psexec to login to another windows machine (on the same network as the proxy machine). This will emulate the lateral movement.

3. Then on the proxy Windows machine, use psexec to copy the Cobalt.Client.exe file on the other Windows system(s).  Then, execute the malware on that system that the file was just sent to. 
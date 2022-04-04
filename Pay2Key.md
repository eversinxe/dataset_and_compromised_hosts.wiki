This page will contain information on the Pay2Key Ransomware and questions I have on how to emulate it.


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
- Ask Duane about RDP emulation accuracy, RSA/AES encryption and the lateral movement.
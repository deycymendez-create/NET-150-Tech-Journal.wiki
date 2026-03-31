A brief (one sentence) summary describing what you did in the lab.
- In this lab, I configured RIPv2 on multiple routes to enable dynamic routing and verified that all networks could communicate with each other. 


Any commands or instructions that you found useful and will need to use again in the future?
- router rip 
- version 2
- network 
- show ip route  


Any problems you ran into during the lab, and what troubleshooting steps you took to fix them
- One problem I ran into was that the devices could not communicate at first. I fixed this by checking that I used the correct network addresses, making sure all interfaces were enabled with "no shutdown", and confirming that RIPv2 was set with the "Version 2" command. I also used "show ip route" to verify that routes were being learned correctly. 
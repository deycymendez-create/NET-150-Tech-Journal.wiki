A brief (one sentence) summary describing what you did in the lab. 
- In this lab, I configured OSPFv2 on three Cisco routers (R1, R2, R3) in Packet Tracer to allow them to automatically learn and share routes using OSPF broadcasts in area 0. 

Any commands or instructions that you found useful and will need to use again in the future?
- router ospf 1 
- network 
- show ip ospf, neighbor 
- show ip route ospf 
- show ip ospf 1 
- show ip interface brief 

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them
- During the lab, R2 was not showing any OSPF neighbors after configuration. after troubleshooting. I discovered that R1 was only configured with 2 network statements, but looking at the network diagram, R1 is actually connected to 3 networks (192.168.20.0, 10.10.20.0, and 10.10.10.0). Once I added the missing third network statement to R1's OSPF configuration, R2 was able to successfully find its OSPF neighbors. 
A brief (one sentence) summary describing what you did in the lab.
- In this lab, we had to capture and analyze ICMP traffic in Wireshark to observe MAC address behavior and ARP communication within a local area network 


Any commands or instructions that you found useful and will need to use again in the future.
- ipconfig /all --> used to identify the workstation IP configuration, MAC address, and default gateway 
- ping (address) --> used to test connectivity and generate ICMP traffic 
- icmp --> used to isolate and analyze ICMP (ping) packets in a capture 

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
- At first, when I tried to use the command prompt/terminal, it was very slow, but other than that i didn't run into any problems during this lab 


Questions: 

What is a MAC address, and what are its components?
- A MAC address is a 48-bit (6-byte) physical identifier assigned to a network interface controller (NIC) by the manufacturer, used to identify devices on a local network. It is typically represented as 12 hexadecimal characters. 

How to get a MAC address.
- To find a MAC address, use the command prompt/terminal (ipconfig/all) on Windows. 

What is Wireshark and how to use it. 
- Wireshark is a network packet analyzer. A network analyzer presents captured packet data in as much detail as possible. Wireshark can capture traffic from many different network media types. To use wireshark you first download it and install the application, then select an active network interface (e.g Wifi or Ethernet) from the main screen to begin capturing traffic by clicking the blue shark fin icon. 

How to find a protocol in Wireshark.
- You can find a protocol in Wireshark by summarizing all protocols in a capture, filtering for specific ones, or inspecting individual packets. 
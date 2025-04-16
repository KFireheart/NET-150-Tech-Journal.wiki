# Kele's Tech Journal

## [Lab 1-1:](https://docs.google.com/document/d/1VWjrH4O9snz1fMgH1spULN-3oWrX9_hvDmO2CsgImTE/edit?tab=t.0)
* Used Win-10 VM to ping and identify ip addresses

## [Lab 2-1](https://docs.google.com/document/d/1v1zZfDnr2gY_IJgZYHVijaXdb4Ef3jOnRMTCoY5JKSY/edit?tab=t.0)
* Downloaded Cisco Packet Tracer
* Created a simulated LAN network
* Pinged a computer within the network
* [Packet Tracer File](https://drive.google.com/file/d/1Q2StViYs18GOo6EwsDSglUzYi4_cqYAf/view?usp=sharing)

## [Lab 2-2](https://docs.google.com/document/d/1v9zB4ckKLTeldXIwubdRvMzczbKVzFOU38PCZ2EdHEk/edit?tab=t.0)
* Recorded ip addresses
* Observed how WireShark can help you see signal transmissions across LAN networks

## [Lab 3-1](https://docs.google.com/document/d/1JMvzaRN9uyGLWPUlqwJJwpwQgZG0RKNyw4805UD9sJQ/edit?tab=t.0)
* Recorded the results of arp -d using Wireshark
* Pinged neighboring computer and recorded using Wireshark
####     Overall this lab was cool, and demonstrated how broadcasting a message to find an IP address works

## [Lab 3-2](https://docs.google.com/document/d/1WMn-bgkqcWmq0GOzEIJt8JMoC9uAzvtHSt9ED51h2YY/edit?tab=t.0)
* Recorded results of pinging neighboring computer
* Examined MAC addresses of Google and neighboring computer
#### Overall this lab helped me understand how Mac addresses are visible during ping requests, and how if the ping isn't on the same LAN it will just spit back my default gateway MAC address.

## [Lab 4-1](https://docs.google.com/document/d/1Z3WEFn3ycxCbQIQ2zTQE7mkrnS488tHV7ZdDDrnc6o4/edit?tab=t.0)
* Used Cisco Packet tracer to set up a mini LAN network
* Interfaced with Cisco switch to see the mac address table: show mac-address-table
* [Cisco Packet Tracer file](https://drive.google.com/file/d/1D3yU2hneoHa6ZkE-EAcwYd-jRB2GMKPY/view?usp=sharing)

## [Lab 4-2](https://docs.google.com/document/d/1bTWQvEVAREl7koEaP_sCdXVij7uzJ-Hru81t1uu9L7A/edit?tab=t.0)
* Used Cisco Packet Tracer to observe pings with a multilayered switch
* To add the default gateway on a PC: Go to Config/Settings/Default Gateway
* To add IP addresses/subnet masks to a multilayered switch: Config/fast ethernet
* To enter simulation mode, press the simulation button in the bottom right corner
* To show different packets in this mode press: Show All/None

## [Lab 4-3](https://docs.google.com/document/d/1ymSemftVAWSGCRNEKs0HZfWhe6P1coHOefaLqTnOrWw/edit?tab=t.0)
* Used Cisco Packet Tracer to simulate two different switches connected to the same router
* Pinged from one side of switch 1, to the other side of switch 2
* Used simulation mode to see how HTTP packets traverse through the network
* Troubleshooting: I attempted to fix my issue with not being able to ping by looking at where the packet stopped(before the default gateway)

## [Lab 5-1](https://docs.google.com/document/d/1OFmxDZ-e3o7DyLdEJeWWnOalWV-NSBUTWDN59FBR21Q/edit?tab=t.0)
* Used Packet Tracer to make a 3 networks all connected to one router
* To connect to the router I used straight through cables
* I added an IP address to the router's ports
* I added the same IP of the ports for the default gateway for each computer, and then assigned each one a unique IP address

## [Lab 6-2](https://docs.google.com/document/d/1asbaItPFOTGf3sdSC5NxmP2K2LSnc56hJZuGfKbvFzk/edit?tab=t.0)
* Using Packet tracer I made 3 different subnets all under the same network

## [Lab 7-1](https://docs.google.com/document/d/1ghuFFpP7TwYpuceebcXa6ANUSTErgecZE7AaAlplZ5Q/edit?tab=t.0)
* Using Packet tracer I made 6 networks, connected over 2 different LANs
* I attempted to get the pings to work from one LAN to another but I was unsuccessful
* I was successful with getting the devices to ping each other on the same LAN, but I wasnt able to get the message to completely cross and come back.
* [Packet Tracer file](https://drive.google.com/file/d/1Xrke6mZIDcgo4m_mGWJ4jdHLnj0nmflt/view?usp=sharing)

## [Lab 9-1](https://docs.google.com/document/d/1tMxAlNbeYtWAH8GLvzargQrft8kU6qqbk5TcwOGtaxE/edit?tab=t.0)
* Using Packet tracer I added static routes to a network with 3 subnets
* I did this by using the command in the CLI called: ip route 0.0.0.0 255.255.255.0 0.0.0.0
* Note make sure to change the end hop to the current port you want to go to
* [Packet tracer file](https://drive.google.com/file/d/1tsR2utjO_zlmbrYnQZ_aCambDkiS0ums/view?usp=sharing)

## [Lab 9-2](https://docs.google.com/document/d/1ftvkHLC1LBgWXYxGdhTH-ttwgvj_ICqlpW9pfVlDz0g/edit?tab=t.0)
* Using packet tracer I created 2 LANs connected with two routers
* Each LAN had 2 subnets
* Using static routing I connected the two routers with a serial connection
* [Packet Tracer File](https://drive.google.com/drive/folders/1-Nk2JhSQjaBWLAEU8IvkFJfmIQksU3EF)

## [Lab 10-1](https://docs.google.com/document/d/18O6icJGKwKzX19YV8XuXmb6co6qA3kY-288XirOzq6g/edit?tab=t.0)
* Using packet tracer I added RIP routing to 3 LANs
* Using the CLI interface I put in these commands: enable, config, router rip, version 2, network 0.0.0.0
* Note: Always make sure that you only add the current network the router is on and the next hop
* [Packet Tracer File](https://drive.google.com/file/d/1_LAqNLKIFVVyZqY_a3xotIZR2c3xcbaE/view?usp=sharing)

## [Lab 11-1](https://docs.google.com/document/d/1k9vLFo-qfeKEqYLh09hqlql4U7uDYXOKiPRAGao0wGw/edit?tab=t.0)
* Using packet tracer I added VLANS to simulate how wifi vlans work
* To add a vlan on a switch: config > VLAN > vlan number, vlan name
* To add a vlan to a port on a switch: config > fastEathernet > vlan dropdown
* To add a trunk configuration: config > fastEathernet > change from access to Trunk 
* [Packet Tracer File](https://drive.google.com/file/d/1YycmLWbPLqp-jhCX_ZNzzR9htfs2Eaan/view?usp=sharing)

## [Lab 11-2](https://docs.google.com/document/d/1fpCw2RVrB8jOGvroeTqaTScuxCljpYHk78Nk4ZpHXyA/edit?tab=t.0)
* Using packet tracer I added the ability to ping all pcs on the network
* I did this by adding a new trunk port connecting to a router
* I used these commands to fix an issue with ne vlan:
 * config t
 * interface FastEthernet0/0.10
 * no encapsulation dot1Q 10 native
 * encapsulation dot1Q 10
 * ip address 192.168.10.1 255.255.255.0
* [Packet Tracer File](https://drive.google.com/drive/folders/1-Nk2JhSQjaBWLAEU8IvkFJfmIQksU3EF)

## [Lab 12-2 ](https://docs.google.com/document/d/1dTGYZ6ZdNKrSxMEqx3sMoUZdIk8p0n1q8X28Bjc4Qw8/edit?usp=sharing)
* Used packet tracer to build a WAN
* Setup Wireless router
* Setup Wireless connections on 3 laptops
* Checked connectivity to web server using the web browser on each laptop
* [Packet Tracer File](https://drive.google.com/file/d/1yOwn7vNKWu7YbYJognCm3I1adQGysgJo/view?usp=sharing)

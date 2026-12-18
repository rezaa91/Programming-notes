# Networking Basics


## The layers: a mental map


Networking is split into layers. Each layer solves one small problem and relies on the layer below it. When you send data, each layer wraps it in an "envelope" with its own address info (*encapsulation*). The receiver unwraps the envelopes in reverse.


| Layer | Name | Problem it solves | Examples |
| --- | --- | --- | --- |
| 7 | Application | What the apps say to each other | HTTP, DNS, DHCP |
| 4 | Transport | Which app on the machine gets the data | TCP, UDP, ports |
| 3 | Network | Getting data between different networks | IP addresses, routers |
| 2 | Data link | Getting data between devices on the *same* network | MAC addresses, switches |
| 1 | Physical | Moving raw bits over a cable or radio | Ethernet cable, Wi-Fi |



(The real model, OSI, has 7 layers. Layers 5 and 6 are rarely talked about separately.)


People use the numbers as shorthand: an "L2 switch" works with MAC addresses, an "L3 router" works with IP addresses.


## Part 1: Devices on the same local network (Layer 2)


**MAC address**: A unique ID stamped into every network card at the factory, like `aa:bb:cc:11:22:33`. It's like a serial number. It's good for identifying a device *on your local network*, but says nothing about where in the world the device is.


**Switch**: A box with many ports that connects wired devices together. It learns which MAC address is plugged into which port, and keeps this in a list (the *MAC table*). When data arrives for a MAC, it sends it out of only the right port instead of to everyone. If it doesn't know the destination yet, it sends it to all ports (*flooding*) and learns from the reply.


**Wi-Fi**: Ethernet without the cable. Devices send data by radio instead. Because radio is shared, devices take turns "talking".


**Access point (AP)**: The box that provides Wi-Fi. It connects wireless devices to the wired network, usually by plugging into a switch. Think of it as a switch port that works over the air.


**VLAN**: Imagine one switch, but you want staff, guests, and smart-home gadgets kept separate. A VLAN splits one physical switch into several *virtual* switches that can't see each other's traffic. Each VLAN is its own separate little network.


**Trunk**: A single cable that carries traffic for *many* VLANs between switches. Each frame gets a small tag (the VLAN number, via 802.1Q) so the other end knows which VLAN it belongs to. A normal port, called an *access port*, carries just one VLAN and no tags.


**STP (Spanning Tree Protocol)**: For reliability, people connect switches with extra cables as backups. But this creates loops, and broadcast traffic would circle forever and crash the network. STP automatically switches off some links so there are no loops, and turns them back on if a main link fails.


**LACP**: Combines several cables between two devices into one bigger, more reliable link. Two 1 Gbps cables can act like one 2 Gbps link, and if one cable breaks, the other keeps working. STP sees the bundle as a single link, so it doesn't block it.


## Why MAC addresses aren't enough


MAC addresses have no structure, like a list of random serial numbers. They don't tell you *where* a device is. To reach any device in the world using MACs, every switch would have to remember every device in the world, and every "who's there?" shout (a *broadcast*) would reach the whole planet. That doesn't scale.


We need addresses with structure, like postal addresses (country → city → street → house). That's what IP addresses give us.


## Part 2: Connecting different networks (Layer 3)


**IP address**: A structured address like `192.168.1.25`. It has two parts: a *network* part (the street) and a *host* part (the house number). Devices on the same street can talk directly. Everyone else is reached via a router.


**Subnet mask**: Tells you where the street ends and the house number begins. `255.255.255.0` (also written `/24`) means "the first three numbers are the street, the last is the house". So `192.168.1.25` and `192.168.1.40` are neighbours, but `192.168.2.5` is on a different street. A device uses this to answer one question: *is the destination local, or do I need to ask the router?*


**Router**: A device that connects different networks and passes packets between them. It's the sorting office of the internet.


**Default gateway**: The router your device uses for anything *not* on its own network. Your device effectively says, "I don't know where that is, so I'll hand it to you."


**ARP**: Your device knows the destination IP, but at the last step of delivery it needs the MAC. So it shouts to the local network, "Who has `192.168.1.1`?", and the owner replies with its MAC. ARP translates IP → MAC. Devices remember the answers for a while.


**Routing table**: The router's cheat sheet. It's a list like "for network X, send via Y". When a packet arrives, the router finds the most specific matching entry. There's usually a catch-all entry (`0.0.0.0/0`) meaning "everything else, send that way" (towards the internet).


**Static vs dynamic routing**:


- *Static*: A human types in the routes. Simple and predictable, but if a link breaks, nothing adapts.
- *Dynamic*: Routers talk to each other (using protocols like OSPF or BGP), share what they know, and automatically find new paths when something fails. Better for big networks, but more complex.


## Life of a packet


Your laptop (`192.168.1.10`) wants to load a website:


1. The laptop checks the destination IP against its subnet mask: *not local*. So it will send the data to the **default gateway** (your router).
2. It uses **ARP** to learn the router's MAC address, then sends the data with the router's MAC on the outside.
3. The **switch** reads the MAC and forwards the data to the router's port.
4. The **router** looks at the destination IP, checks its **routing table**, and picks the next router to send it to. It puts on a new MAC for the next hop.
5. Each router repeats this until the last one can reach the server directly.


The key insight: **MAC addresses change at every hop, but IP addresses stay the same from start to finish.** The MAC is "who's next on this leg", while the IP is "the final destination".


## Services that make it all work


**DHCP**: When you join a network you need an IP address, subnet mask, gateway, and DNS server. DHCP hands these out automatically, like a hotel front desk giving you a room key. Without it you'd configure every device by hand.


**DNS**: The internet's phonebook. You type `github.com`, and DNS looks up the IP address, because computers route using IPs, not names.


**Private IPs**: Some ranges are reserved for internal use and can't be used on the public internet: `10.x.x.x`, `172.16.x.x–172.31.x.x`, and `192.168.x.x`. Every home and office can reuse them, so your `192.168.1.10` is the same as thousands of others. This saves the limited supply of public IPs.


**NAT & PAT**: Since private IPs can't go on the internet, your router swaps your private address for its one public address on the way out, and swaps it back on the way in. When many devices share that single public address, the router also tracks a different *port number* for each conversation, so it knows which reply belongs to which device. That port-tracking version is called **PAT**, and it's what home routers actually do.


## Ports, TCP and UDP, and security (Layer 4+)


**Ports**: A computer runs many apps at once, but has one IP address. A port number (0–65535) says which app the data is for. It's like an apartment number within a building (the IP). Web traffic uses port 80 (HTTP) or 443 (HTTPS), SSH uses 22, and DNS uses 53.


**TCP vs UDP**: Two ways of delivering data.


- *TCP*: Careful and reliable. It sets up a connection first (a "handshake"), checks everything arrived, resends anything lost, and keeps things in order. Like registered post. Used for websites, email, and file transfers.
- *UDP*: Fast and no-fuss. It just sends, with no checking. Like dropping a postcard in the post box. Used where speed matters more than perfection: video calls, gaming, and DNS lookups.


**ACL (Access Control List)**: A list of allow/deny rules on a router or switch, like a guest list at a door. "Allow web traffic, block everything else." Rules are checked from top to bottom, and the *first match wins*. If nothing matches, the traffic is denied (there's a hidden "deny all" at the end).


**Firewall**: A security guard between networks, deciding what's allowed in and out. Most are *stateful*: they remember outgoing requests, so the replies are let back in automatically, while unsolicited incoming traffic is blocked. It's like an ACL with a memory.



## Quiz


1. What does a switch use to decide which port to send data out of?
2. Why can't MAC addresses alone be used to deliver data across the whole internet?
3. What's the difference between an access port and a trunk?
4. What problem does STP prevent?
5. Your laptop is `192.168.1.10/24` and wants to reach `192.168.2.5`. Where does it send the data first, and how does it find the right MAC?
6. As a packet travels across several routers, which address changes at each hop, the MAC or the IP?
7. Besides an IP address, what else does DHCP give you?
8. How can lots of devices at home share a single public IP address?
9. Give an example of when you'd choose UDP over TCP.
10. An ACL contains only one rule: `permit tcp any any eq 443`. What happens to traffic on port 80, and why?
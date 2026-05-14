# network division
a network is divided from big network is called **subnet/sub-network**.
* we can use some techniques to segment and classify our networks.
* if we have a campany ISP gives us 1 address of class A/B so we have to segment and use this
     IP effectively for each department for this we can use some techniques:
     1. virtual local area network(VLAN)
     * this means creating different virtual LAN based on 1 IP.
     2. Subneting
     * this is segmenting the ip address based on the subnet masks.
# MAC Address
it is given by a manufacturer of that network adapter
* network adapter is a hardware device that helps us to have connection(our wifi adapter or our ethernet port)
* it is alphanumeric with 2 part:
    * Organizational unique ID
    * Universal Administered Address
flat name space of 48 bits
  * typically written in six octates in hex
  * eg 00-15-C5-49-04-A9
* organizationally unique identifier
    * assigned by IEEE registration authority
    * determines the first 24 bit of the address
    * EG: 00-15-C5 corresponds to "Dell inc"
* remainder of the MAC address
    * allocate by the manufacturer
    * EG: 49-04-A9 for my ethernet card
# OSI(open system interaction) reference model
* back in the days different company devices cant communicate or create network with each other. 
* OSI reference model: internationally standardized network architecture.
* specified in ISO 7498
* it is an idea model to show the way of network work
* model has 7 layers
* it shows how data transfers between 2 hosts/servers
# the way data transfer
* it have 7 layers.
* layer 1-4 relate to communication technology.
* layer 5-7 relate to user applications.
* the sequence is reversed when sender and receiver use it.But we consider and count it from the receiver side.
# Network protocol
* network protocols are the rules and conventions that govern hoe data is transmited and recieved over a network.they define the methods for communication between nerwork devices,ensuring data is properly packaged,transmited and understood.
* these protocols have their own name and abbreviation
## layer 6: presentation layer
*  related to representation of transmitted data
* provides services for secure efficient data transmission
```
example: data encription and data compression
```
* your data is compressed and encrypted but it is not yet changed.
* **PROTOCOL: SSL**
## layer 5: session layer
* allows two applications on different computers to establish use and end a session.
* established dialog control
* performs token management and synchronization.
* you data is still data not changed this layer just establishes like it makes the way for the file or the data to be transmitted.
* it is the path
* **PROTOCOLS: RPC,NETBIOS** 
## layer 4: transport layer
manages transmission packets
* if it is long messages when necessary in to  small packets for transmission.[sender]
* reassembles packets in correct order to get the original messege.[receiver]
* handle error recognition and recovery
* your data is segmented
* **PROTOCOL: TCP,UDP**
# layer 3: network layer
* manages addressing/routing of data with in the IP range.
* determines the route from the source to the destination computer.
* manages traffic problems, such as switching,routing,and controlling the congestion of data packets.
* source IP and destination IP is set in other word it sets the rout 
* your data is PACKETS
* **PROTOCOL: ICMP,ARP,NAT,IP**
# layer 2: data link layer
packages raw bits from the physical layer into frames(logical, structured packets for data).[receiver]
* provides reliable transmission of frames.
* your data is FRAMES
* **PROTOCOL: PPP,NDP,CDP**
* source MAC and destination MAC is written
# Layer 1: physical layer
* transmits bits from one computer to another
* regulates the transmission of a stream of bits over a physical medium
* defines hoe the cable is attached to the network adapter and what transmission techniques is used to send data over the cable.Deals with issues like:
    * the definition of 0 and 1 e.g.how many volts reprents a1, and how long a bit lasts?
    * how many pins a connector has and what the function of each pin is?
* your data is BITS
* PROTOCOL: RS-499
# TCP AND UDP
what is TCP
* reliable
* connection oriented protocol
* which means it established a connection between the receiver and sender.
* it uses **3 way hand shake**
* used on email, chat, watching online videos, simple browsing
what is UDP
* connectionless
* less reliable, bu faster and more straightforward.
* its often used in situations where higher speeds are crucial like in streaming.
# TCP/IP model
* it is a reference model like the OSI model
* is  the new and most used model at this time
* it have 4 layers
* application,presentation and session layers are combined together and called application
* data link layer and physical layer combined and called network access layer.
# Networking tools
in nerworking there are many hardware devices that are used to connect different computers and create network.
* to understand the devices lets classify them based on the OSI layers we have learned.
* ```
   layer 7: firewall
   layer 6: no device
   layer 5: no device
   layer 4: no device
   layer 3: routers,layer 3 switch
   layer 2: swithch, bridge
   layer 1: hub. cables, repeater
  ```
  - ### hub layer1
  - a basic device that connects multiple devices in a network
  - it broadcasts data to all devices connected to it.
  * ### repeater layer1
  * helps to boost/amplify the speed of the internet, in long route
  * ### layer 1 network cables
  * these are cables which are used to connect 2 different network devices/computers
  * there are many cable types.
    1. coaxial cable
    * primarily used for cable television,internet connections and others types of data transmission over long distances
    * it is  capable of carrying high-frequency signals with  minimal interface.
    * coaxial  cables are thicker and less flexible making installation more difficult in tight spaces.
    2. twisted pair
    *  widely used in telecommunication and computer networks including ethernet networks
    * over ling distance twisted pair cables are more susceptible to signal degradation compared to coaxial and fiber optics cables.
    3. fiber optics
    * used for high speed data transmission especially in internet backbones, long-distance telecommunications and in environment requiring high bandwidth.
    * fiber optics cables are more expensive and delicate compared to coaxial and twisted pair cables. installation requires high skill.
     
## layer 1&2: network interface card( NIC )
* NIC is a hardware component typically a circuit board or chip installed on the computer  so it can connect to network
* works with bit which makes it working with electricity.
* it is both a physical layer and data link layer device.
* provides physical access in the way of networking medium and serves as a data link layer by giving low level addressing system by the use of MAC addresses that are uniquely assigned to the network
# layer 2:  switches
* operates on layer 2 to connect devices on the same network.
* it is cleaver enough to use MAC address of the connected devices which makes it to send the intended data to the intended receiver unlike hub which transmits the data to all connected devices
# layer 3: routers
they route data between different networks by using IP addresses
it determines the best path for data to transfer across networks.
## modern WiFi routers
they contain different different devices in one.
```
1. router
2. switch
3. wireless AP
4. modem
```
# layer 7: firewall
* it is a network security devices that monitors incoming and outgoing network traffic and decides whether to allow or block specific traffic based on a defined set of security rules.
* its just a collection of rules to allow and deny network traffics.
# virtual networking
* it is the process of combining network resources and functionality into a software-based virtual network.
* this allows administrators to create and manage virtual networks independently of thr physical hardware that traditionally delivered those resources
## types

1. bridged networking
* connects VMs directly to the physical network.
* each VM gets its own IP address
* it takes it like areal computer not like virtual computer.
2. NAT networking
* the VMs share the host machines IP address.
* suitable for isolating VMs from the external network
3. host only networking
*  allows communication only between the VM and the host
* it doesn't have connection with the router.
* mostly used in the time of testing and developing

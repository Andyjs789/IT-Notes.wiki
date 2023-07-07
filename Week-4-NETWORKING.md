# Networking  
- **Internet**  
  - The physical connection of computers and wires around the world.  
- **The Web**  
  - The information on the internet.  
- **Servers**  
  - Stores websites that we use  
- **Clients**  
  - Machines we use like phones, laptops, consoles.  
  - Clients request content, such as pictures and websites from *servers*  
  - Clients don't directly connect to the internet, but connect through an internet service provider (ISP).  
    - Comcast, Ziply, CenturyLink  
- **IP Address**  
  - Computers on a network have an identifier  
- **MAC address**  
  - Generally permanent and hard-coded onto a device.  
  - Unique to the individual, it's a 48-bit number normally represented by six groupings of two hexadecimal numbers. 
    > EX: An IP address is your house address, while the MAC address is the name of this recipient of the letter.  
- **Packet**  
  - When we move data through the network, we break them down into packets. 
    - Basically, the computer will send a packet to get permission to access Google. The packet knows the IP address but unsure how to get there and goes through countless networks to deliver the packet to Google and Google will send a packet back giving permission.   

## Networking Hardware  
- **Fiber Optics**  
Cables contain glass fibers that move data through light instead of electricity.  
  - Most expensive method but also allows greater speed than all other methods.  
- **Router**  
  - Connects lots of different devices together and helps route network traffic.  
  - Utilizes network protocols to help determine where to send the packets.  
    - **Network Protocol**  
      - A network protocol is an established set of rules that determine how data is transmitted between different devices in the same network.  
  - Sending a packet to a different location that is not connected to our router; they go through many different routers, switches and hubs. 
      - **Switches**  
        - Can isolate data transmissions to a specific device. 
          - >EX: Think of switches like mail rooms in a building, routers get our letters to the building, but once we're inside we use the mail room to figure out where to send a letter.  
      - **Hubs**  
        - This is a very simple device that connects together multiple local area network (LAN) devices. The only function of the hub is repeating the electrical signals received on one port, relaying those signals to all other connected ports.  
        - Devices that serve as a central location through which data travels though.
  - **Network Stack**  
A set of hardware or software that provides the infrastructure for a computer. All the components that makes up computer networking.  
>Note: Hub = PCS only and Switches = various devices  

## TCP/IP  
- **Internet Protocol** (IP)  
  - Responsible for delivering our packets and routing them to the right computers.  
    - IP being the location and device whereabout holders.  
- **Transmission Control Protocol** (TCP)  
  - Handles reliable delivery of information from one network to another.  
    - Establishes and maintains network conversations by which applications can exchange data.  

## Internet  
- **Uniform Resource Locator** (URL)  
The home address for the website.  
- **Domain name**  
  - Reddit, Facebook, any name made from anyone for a website.  
- **Domain Name System (DNS)**  
  - Acts like an Internet Directory. 
    - >Ex: The computer doesn't know what Google.com is, but it knows how to get an IP address with DNS.  
  - Every time you go on a website, the computer is performing a DNS look up to find the IP address of the website name that was typed in.  
  - **Internet Corporation for Assigned Names and Numbers (ICANN)**  
    - Where websites names are registered. 

## Limitation of the internet  
- **IPV4**  
Consists of 32 bits separated into four groups.  
  - >EX: 192.166.201.254  
    - There are more websites in the world than there are IPV4 addresses; so they created IPV6.   
- **IPV6**  
Consists of 128 bits. 
  - >EX: 379f:3e7d:4860:0000:0000:66ee:1336:2213  
- **Network Address Translation (NAT)**  
  - Lets organizations use one public IP address and many private IP addresses within the network.  
    - EX: Think of that like a receptionist that a company. You what number to dial to get to the company. Once you reach the receptionist, he can transfer your call to one of the private numbers inside the company.  

## Privacy and Security  
- **Children's Online Privacy Protection Act (COPPA)**  
Regulates the information we show to children under the age of 13.  

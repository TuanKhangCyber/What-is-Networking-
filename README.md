# What-is-Networking

Networking is the process of connecting computers and devices to exchange data and share resources. It involves hardware like routers, switches, and access points, and uses protocols such as TCP/IP. Networking enables communication, internet access, remote work, and secure data sharing across systems.

---

<p style="font-size:14px; line-height:1.6">

## What is Networking?

Networks are simply things connected. For example, your friendship circle: you are all connected because of similar interests, hobbies, skills and sorts.

Networks can be found in all walks of life:

- A city's public transportation system
- Infrastructure such as the national power grid for electricity
- Meeting and greeting your neighbours
- Postal systems for sending letters and parcels

But more specifically, in computing, networking is the same idea, just dispersed to technological devices. Take your phone as an example; the reason that you have it is to access things. We'll cover how these devices communicate with each other and the rules that follow.

In computing, a network can be formed by anywhere from 2 devices to billions. These devices include everything from your laptop and phone to security cameras, traffic lights and even farming!

Networks are integrated into our everyday life. Be it gathering data for the weather, delivering electricity to homes or even determining who has the right of way at a road. Because networks are so embedded in the modern-day, networking is an essential concept to grasp in cybersecurity.

Take the diagram below as an example, Alice, Bob and Jim have formed their network! We'll come onto this a bit later on.

</p>

<img src="https://github.com/user-attachments/assets/99861511-8a3d-4762-aa1f-7af72bdaf6f6" width="400">

<p style="font-size:14px; line-height:1.6">

Networks come in all shapes and sizes, which is something that we will also come on to discuss throughout this module.

---

### The Question

**What is the key term for devices that are connected together?**  
Answer: `Network`

---

## What is the Internet?

Now that we've learnt what a network is and how one is defined in computing (just devices connected), let's explore the Internet.

The Internet is one giant network that consists of many, many small networks within itself. Using our example from the previous task, let's now imagine that Alice made some new friends named Zayn and Toby that she wants to introduce to Bob and Jim. The problem is that Alice is the only person who speaks the same language as Zayn and Toby. So Alice will have to be the messenger!

</p>

<img src="https://github.com/user-attachments/assets/5b558334-0b1f-4b2e-b750-74e5f3c30e92" width="400">

<p style="font-size:14px; line-height:1.6">

Because Alice can speak both languages, they can communicate to one another through Alice — forming a new network.

The first iteration of the Internet was within the ARPANET project in the late 1960s. This project was funded by the United States Defence Department and was the first documented network in action. However, it wasn't until 1989 when the Internet as we know it was invented by Tim Berners-Lee by the creation of the World Wide Web (WWW). It wasn't until this point that the Internet started to be used as a repository for storing and sharing information, just like it is today.

Let's relate Alice's network of friends to computing devices. The Internet looks like a much larger version of this sort of diagram:

</p>

<img src="https://github.com/user-attachments/assets/a5d810ae-0ead-4f3e-81ea-6384ad3b106f" width="500">

<p style="font-size:14px; line-height:1.6">

As previously stated, the Internet is made up of many small networks all joined together. These small networks are called private networks, where networks connecting these small networks are called public networks -- or the Internet! So, to recap, a network can be one of two types:

- A private network  
- A public network  

Devices will use a set of labels to identify themselves on a network, which we will come onto in the task below.

---

### The Question

**Who invented the World Wide Web?**  
Answer: `Tim Berners-Lee`

</p>

---

<p style="font-size:14px; line-height:1.6">

## Identifying Devices on a Network

### IP Addresses

Briefly, an IP address (or Internet Protocol) address can be used as a way of identifying a host on a network for a period of time, where that IP address can then be associated with another device without the IP address changing. First, let's split up precisely what an IP address is in the diagram below:

</p>

<img src="https://github.com/user-attachments/assets/8fcf87ca-d2be-4640-97f0-eaaf5e56fe73" width="500">

<p style="font-size:14px; line-height:1.6">

An IP address is a set of numbers that are divided into four octets. The value of each octet will summarise to be the IP address of the device on the network. This number is calculated through a technique known as IP addressing & subnetting, but that is for another day. What's important to understand here is that IP addresses can change from device to device but cannot be active simultaneously more than once within the same network.

IP Addresses follow a set of standards known as protocols. These protocols are the backbone of networking and force many devices to communicate in the same language, which is something that we'll come onto another time. However, we should recall that devices can be on both a private and public network. Depending on where they are will determine what type of IP address they have: a public or private IP address.

A public address is used to identify the device on the Internet, whereas a private address is used to identify a device amongst other devices. Take the table & screenshot below as an example. Here we have two devices on a private network:

</p>

| **Device Name**      | **IP Address**   | **IP Address Type** |
|----------------------|------------------|----------------------|
| DESKTOP-KJE57FD      | 192.168.1.77     | Private              |
| DESKTOP-KJE57FD      | 86.157.52.21     | Public               |
| CMNatic-PC           | 192.168.1.74     | Private              |
| CMNatic-PC           | 86.157.52.21     | Public               |

<img src="https://github.com/user-attachments/assets/b79f6575-4308-4ecf-afe1-f6a076284382" width="400">

<p style="font-size:14px; line-height:1.6">

These two devices will be able to use their private IP addresses to communicate with each other. However, any data sent to the Internet from either of these devices will be identified by the same public IP address. Public IP addresses are given by your Internet Service Provider (or ISP) at a monthly fee (your bill!)

</p>

<img src="https://github.com/user-attachments/assets/45c028ca-3791-4a4e-969e-b84d08c437ec" width="300">

<p style="font-size:14px; line-height:1.6">

As more and more devices become connected, it is becoming increasingly harder to get a public address that isn't already in use. For example, Cisco, an industry giant in the world of networking, estimated that there would be approximately 50 billion devices connected on the Internet by the end of 2021. (Cisco., 2021). Enter IP address versions. So far, we have only discussed one version of the Internet Protocol addressing scheme known as IPv4, which uses a numbering system of 2^32 IP addresses (4.29 billion) -- so you can see why there is such a shortage!

IPv6 is a new iteration of the Internet Protocol addressing scheme to help tackle this issue. Although it is seemingly more daunting, it boasts a few benefits:

- Supports up to 2^128 of IP addresses (340 trillion-plus), resolving the issues faced with IPv4  
- More efficient due to new methodologies  

The screenshot below compares both an IPv6 and IPv4 address.

</p>

<img src="https://github.com/user-attachments/assets/6b7031ac-e232-4209-8087-5b191e65fafc" width="500">

<p style="font-size:14px; line-height:1.6">

---

### MAC Addresses

Devices on a network will all have a physical network interface, which is a microchip board found on the device's motherboard. This network interface is assigned a unique address at the factory it was built at, called a MAC (Media Access Control ) address. The MAC address is a twelve-character hexadecimal number (a base sixteen numbering system used in computing to represent numbers) split into two's and separated by a colon. These colons are considered separators. For example, a4:c3:f0:85:ac:2d. The first six characters represent the company that made the network interface, and the last six is a unique number.

</p>

<img src="https://github.com/user-attachments/assets/744fe440-9d93-4551-ade0-c25a9ec335ef" width="500">

<p style="font-size:14px; line-height:1.6">

However, an interesting thing with MAC addresses is that they can be faked or "spoofed" in a process known as spoofing. This spoofing occurs when a networked device pretends to identify as another using its MAC address. When this occurs, it can often break poorly implemented security designs that assume that devices talking on a network are trustworthy.

Places such as cafes, coffee shops, and hotels alike often use MAC address control when using their "Guest "or "Public" Wi-Fi. This configuration could offer better services, i.e. a faster connection for a price if you are willing to pay the fee per device.  The interactive lab attached to this task has been made to replicate this scenario!

---

### Practical

The interactive labs simulate a hotel Wi-Fi network where you have to pay for the service. You'll note that the router is not allowing Bob's packets ( blue) to the TryHackMe website and is placing them in the bin, but Alice's packets (green) are going through fine because she has paid for Wi-Fi. Try changing Bob's MAC address to the same as Alice's to see what happens.

Deploy the interactive lab and proceed to answer the following questions below.

---

### The Questions

| Question | Answer |
|----------|--------|
| What does the term "IP" stand for? | `Internet Protocol` |
| What is each section of an IP address called? | `Octet` |
| How many sections (in digits) does an IPv4 address have? | `4` |
| What does the term "MAC" stand for? | `Media Access Control` |
| Deploy the interactive lab using the "View Site" button and spoof your MAC address to access the site. What is the flag? | `THM{YOU_GOT_ON_TRYHACKME}` |

</p>

---

<p style="font-size:14px; line-height:1.6">

Ping is one of the most fundamental network tools available to us. Ping uses ICMP (Internet Control Message Protocol) packets to determine the performance of a connection between devices, for example, if the connection exists or is reliable.

The time taken for ICMP packets travelling between devices is measured by ping, such as in the screenshot below. This measuring is done using ICMP's echo packet and then ICMP's echo reply from the target device.

Pings can be performed against devices on a network, such as your home network or resources like websites. This tool can be easily used and comes installed on Operating Systems (OSs) such as Linux and Windows. The syntax to do a simple ping is:


Let's see this in action in the screenshot below:

</p>

<img src="https://github.com/user-attachments/assets/d14876f4-a40d-4d4f-9ad3-d23a9bb04c9d" width="450">

<p style="font-size:14px; line-height:1.6">

Here we are pinging a device that has the private address of **192.168.1.254**. Ping informs us that we have sent six ICMP packets, all of which were received with an average time of **4.16 milliseconds**.

---

Now you are going to do the same thing to ping the address of **8.8.8.8** on the deployable website in this task. Pinging the correct address will reveal a flag to answer the following question below.

---

### The Questions

| Question | Answer |
|----------|--------|
| What protocol does ping use? | `ICMP` |
| What is the syntax to ping 10.10.10.10? | `ping 10.10.10.10` |
| What flag do you get when you ping 8.8.8.8? | `THM{I_PINGED_THE_SERVER}` |

</p>

---


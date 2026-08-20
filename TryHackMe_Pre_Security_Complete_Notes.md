# TryHackMe Pre Security — Complete Cybersecurity Foundations Reference

> **Purpose:** This is my personal reference for the **TryHackMe Pre Security (SEC0)** learning path.  
> It is written so I can come back later when I forget a concept without having to search the internet again.
>
> **Important:** This is a study/reference guide, not a copy of TryHackMe's room text. It explains the concepts in my own words and adds useful context.

---

# 0. What this path is

TryHackMe's current **Pre Security** path was revamped in 2026. It is the beginner foundation path: you learn how computers, operating systems, software, networks and the web work before moving deeper into cybersecurity.

The current path contains **7 modules**:

1. Introduction to Cyber Security
2. Computer Fundamentals
3. Operating Systems Basics
4. Software Basics
5. Network Fundamentals
6. How The Web Works
7. Attacks and Defenses

The current path is designed for complete beginners. The official path currently lists 31 hands-on labs and an estimated learning time of about 19 hours 10 minutes, although actual study time can be much longer if you take notes and practise.

**Official path:** https://tryhackme.com/path/outline/presecurity

---

# 1. Introduction to Cyber Security

## 1.1 Cybersecurity

**Cybersecurity** = protecting computers, networks, applications, devices, accounts and data against unauthorised access, misuse, damage, disruption or theft.

Cybersecurity is not only "hacking".

Major areas include:

- Offensive security
- Defensive security
- Security engineering
- Security operations
- Digital forensics
- Incident response
- Application security
- Cloud security
- Network security
- Identity and access management
- Governance, risk and compliance

---

## 1.2 Offensive Security

**Offensive Security** = thinking and acting like an attacker in order to discover weaknesses before a real attacker can exploit them.

Typical activities:

- Reconnaissance
- Enumeration
- Vulnerability discovery
- Exploitation
- Privilege escalation
- Web application testing
- Network penetration testing
- Social engineering assessments
- Red teaming

### Penetration testing

**Penetration test / pentest** = an authorised security assessment where a tester attempts to exploit weaknesses in a controlled environment.

Important:

> Only test systems you own or have explicit permission to test.

---

## 1.3 Defensive Security

**Defensive Security** = protecting systems and detecting/responding to attacks.

Typical activities:

- Monitoring
- Log analysis
- Alert investigation
- Threat detection
- Malware analysis
- Incident response
- Digital forensics
- Vulnerability management
- Security hardening

---

## 1.4 SOC

**SOC = Security Operations Center**

A SOC is a team/function responsible for monitoring and defending an organisation's systems.

Typical SOC workflow:

1. Collect logs
2. Detect suspicious activity
3. Generate an alert
4. Investigate the alert
5. Determine whether it is a true incident
6. Contain the threat
7. Eradicate the cause
8. Recover systems
9. Document what happened
10. Improve detections and controls

### SOC analyst

A SOC analyst investigates alerts and suspicious activity.

Common things they use:

- SIEM
- EDR
- Firewalls
- IDS/IPS
- Authentication logs
- Windows Event Logs
- Linux logs
- Network traffic
- Threat intelligence

---

## 1.5 DFIR

**DFIR = Digital Forensics and Incident Response**

### Digital forensics

Finding and analysing evidence from computers, phones, disks, memory, logs and other digital systems.

### Incident response

The process of handling a security incident.

A simplified lifecycle:

**Preparation → Detection → Analysis → Containment → Eradication → Recovery → Lessons learned**

---

## 1.6 Threat Intelligence

**Threat Intelligence (TI)** = information about threats, attackers, techniques, infrastructure and indicators that can help defenders make security decisions.

Common indicator types:

- IP addresses
- Domains
- URLs
- File hashes
- Email addresses
- Malware names
- Command-and-control infrastructure

**IOC = Indicator of Compromise**

An IOC is evidence that may indicate a system has been compromised.

---

## 1.7 Malware

**Malware = Malicious Software**

Examples:

- Virus
- Worm
- Trojan
- Ransomware
- Spyware
- Rootkit
- Keylogger
- Botnet malware

### Virus

Malware that normally needs some form of user/system interaction to spread by infecting files or programs.

### Worm

Malware designed to self-propagate, often across networks.

### Trojan

Malicious software disguised as legitimate software.

### Ransomware

Malware that commonly encrypts data and demands payment.

### Spyware

Software designed to secretly collect information.

### Rootkit

Malware designed to hide malicious activity and maintain privileged access.

---

## 1.8 Common security roles

### Penetration Tester

Finds and exploits vulnerabilities with permission.

### Red Teamer

Simulates realistic attackers to test an organisation's overall ability to prevent, detect and respond to attacks.

### Security Analyst

Investigates security events and vulnerabilities.

### SOC Analyst

Focuses heavily on monitoring, detection and incident investigation.

### Security Engineer

Builds and maintains security controls and infrastructure.

### Security Architect

Designs secure systems and networks.

### Digital Forensics Analyst

Collects and analyses digital evidence.

### Incident Responder

Handles active security incidents.

### Malware Analyst

Analyses malicious software.

### Security Consultant

Provides security expertise and assessments to clients.

---

# 2. Computer Fundamentals

# 2.1 What is a computer?

A computer is a system that:

1. Receives input
2. Processes data
3. Stores data
4. Produces output

Examples:

- Desktop PC
- Laptop
- Smartphone
- Server
- Router
- Smart TV
- Game console
- Cloud server

---

# 2.2 CPU

**CPU = Central Processing Unit**

The CPU executes instructions.

Important CPU concepts:

- Cores
- Threads
- Clock speed
- Instruction set
- Cache

### Core

A physical processing unit capable of executing instructions.

### Thread

A logical execution path handled by a CPU.

### Clock speed

Usually measured in GHz (gigahertz). It indicates how quickly CPU clock cycles occur, but higher GHz alone does not automatically mean a faster CPU.

---

# 2.3 RAM

**RAM = Random Access Memory**

RAM is temporary working memory.

Programs currently running need RAM.

RAM is usually **volatile**, meaning its contents disappear when power is removed.

Example:

You open a browser → the browser's active data is loaded into RAM.

---

# 2.4 Storage

Storage keeps data persistently.

Examples:

- HDD = Hard Disk Drive
- SSD = Solid State Drive
- NVMe SSD = Non-Volatile Memory Express Solid State Drive

Unlike RAM, storage retains data after shutdown.

---

# 2.5 Motherboard

The motherboard connects major components.

It can connect:

- CPU
- RAM
- Storage
- GPU
- Network interfaces
- USB devices
- Expansion cards

---

# 2.6 GPU

**GPU = Graphics Processing Unit**

Originally designed mainly for graphics processing, but GPUs can also perform highly parallel computations.

---

# 2.7 NIC

**NIC = Network Interface Controller/Card**

A NIC allows a device to communicate over a network.

Examples:

- Ethernet NIC
- Wi-Fi adapter

A NIC has a **MAC address**.

---

# 2.8 MAC address

**MAC = Media Access Control**

A MAC address is a Layer 2 hardware/network interface address.

Example format:

`00:1A:2B:3C:4D:5E`

MAC addresses are used on local networks for frame delivery.

Important:

- MAC addresses operate at the Data Link layer.
- IP addresses operate at the Network layer.
- A MAC address is not the same thing as an IP address.

---

# 2.9 Client and Server

### Client

A device/application requesting a service.

### Server

A device/application providing a service.

Example:

Your browser = client.

Web server = server.

The browser requests a web page and the server responds.

---

# 2.10 Client-server model

A simplified process:

1. Client creates a request.
2. Request travels through the network.
3. Server receives it.
4. Server processes it.
5. Server sends a response.
6. Client receives and displays the result.

This model appears everywhere in cybersecurity.

---

# 2.11 Peer-to-peer

**P2P = Peer-to-Peer**

Devices can communicate directly and may act as both clients and servers.

Example:

Some file-sharing systems use P2P architecture.

---

# 2.12 Virtualisation

**Virtualisation** = running virtual computers/resources on physical hardware.

A physical computer can run multiple virtual machines.

### VM

**VM = Virtual Machine**

A VM behaves like an independent computer.

Example:

Physical computer → Hypervisor → Kali Linux VM + Windows VM + Ubuntu VM

### Hypervisor

Software/firmware that manages virtual machines.

Type 1:

- Runs directly on hardware.
- Example: VMware ESXi, Microsoft Hyper-V in bare-metal deployments.

Type 2:

- Runs on top of an operating system.
- Example: VirtualBox, VMware Workstation.

### Why cybersecurity uses VMs

VMs are useful for:

- Labs
- Malware analysis
- Penetration testing
- Isolated environments
- Testing configurations
- Running Linux tools

---

# 2.13 Cloud Computing

Cloud computing means using computing resources delivered over a network, usually the internet.

Examples:

- Virtual machines
- Storage
- Databases
- Networking
- Applications

### IaaS

**IaaS = Infrastructure as a Service**

You rent infrastructure such as virtual machines and networks.

### PaaS

**PaaS = Platform as a Service**

The provider manages more of the underlying infrastructure so you can focus on applications.

### SaaS

**SaaS = Software as a Service**

You use a complete software application delivered as a service.

Example:

Web-based email.

---

# 2.14 Public vs private cloud

### Public cloud

Infrastructure provided to customers by a cloud provider.

### Private cloud

Cloud infrastructure dedicated to one organisation.

### Hybrid cloud

Combination of private/on-premises and public cloud resources.

---

# 3. Operating Systems Basics

# 3.1 Operating System

**OS = Operating System**

An operating system manages hardware and provides services to applications.

Examples:

- Windows
- Linux
- macOS
- Android
- iOS

The OS manages:

- CPU
- Memory
- Files
- Users
- Processes
- Devices
- Networking
- Permissions

---

# 3.2 Kernel

The **kernel** is the core part of an operating system.

It communicates with hardware and provides low-level services to applications.

Simplified:

Application → OS interfaces/system calls → Kernel → Hardware

---

# 3.3 Process

A **process** is a running instance of a program.

Example:

Opening a browser creates one or more processes.

Processes have:

- Process ID
- Memory
- Permissions
- Open files
- Network connections

---

# 3.4 PID

**PID = Process Identifier**

A number identifying a running process.

Linux example:

```bash
ps
ps aux
```

---

# 3.5 User and privilege

Operating systems separate users and permissions.

Common Linux accounts:

- Normal user
- root

### Root

`root` is the Linux superuser.

Root has extremely high privileges.

### Administrator

Windows has administrator-level privileges.

A key cybersecurity concept is **least privilege**:

> Give users/processes only the permissions they actually need.

---

# 3.6 File systems

A file system controls how files and directories are stored and organised.

Examples:

- NTFS
- FAT32
- exFAT
- ext4
- APFS

---

# 3.7 Windows basics

Windows commonly uses:

- `C:\`
- `C:\Users\`
- `C:\Windows\`
- `C:\Program Files\`

Windows uses drive letters.

Example:

```text
C:\Users\Matteo\Documents
```

---

# 3.8 Linux basics

Linux commonly has one unified filesystem starting at:

```text
/
```

Important directories:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── sbin
├── tmp
├── usr
└── var
```

### Important Linux directories

`/home`  
Normal users' home directories.

`/root`  
Root user's home directory.

`/etc`  
Configuration files.

`/var`  
Variable data such as logs.

`/tmp`  
Temporary files.

`/bin`  
Essential user commands on many systems.

`/sbin`  
System administration commands.

`/usr`  
Many user applications and supporting files.

`/dev`  
Device files.

`/proc`  
Virtual filesystem exposing process/kernel information.

---

# 3.9 Linux CLI

**CLI = Command-Line Interface**

A CLI lets you interact with the system by typing commands.

Useful commands:

```bash
pwd
ls
cd
mkdir
touch
cp
mv
rm
cat
less
head
tail
grep
find
chmod
chown
ps
top
kill
whoami
id
ip
ss
curl
wget
```

---

# 3.10 Linux commands — reference

### pwd

Print working directory.

```bash
pwd
```

### ls

List files.

```bash
ls
ls -la
```

### cd

Change directory.

```bash
cd /etc
cd ..
cd ~
```

### mkdir

Create directory.

```bash
mkdir lab
```

### touch

Create an empty file or update its timestamp.

```bash
touch notes.txt
```

### cp

Copy.

```bash
cp file.txt backup.txt
```

### mv

Move or rename.

```bash
mv old.txt new.txt
```

### rm

Remove.

```bash
rm file.txt
```

Be careful with recursive deletion.

### cat

Display file contents.

```bash
cat notes.txt
```

### less

Read a file page-by-page.

```bash
less /var/log/syslog
```

### head

Show beginning of file.

```bash
head file.txt
```

### tail

Show end of file.

```bash
tail file.txt
tail -f log.txt
```

### grep

Search text.

```bash
grep "error" log.txt
```

### find

Find files.

```bash
find /home -name "notes.txt"
```

### whoami

Show current user.

```bash
whoami
```

### id

Show user/group identity.

```bash
id
```

### ps

Show processes.

```bash
ps aux
```

### kill

Send a signal to a process.

```bash
kill PID
```

### chmod

Change permissions.

```bash
chmod +x script.sh
```

### chown

Change ownership.

```bash
sudo chown user:user file.txt
```

### ip

View/configure network information.

```bash
ip addr
ip route
```

### ss

View sockets/network connections.

```bash
ss -tuln
```

### curl

Make HTTP/network requests.

```bash
curl https://example.com
```

### wget

Download resources.

```bash
wget https://example.com/file.txt
```

---

# 3.11 Linux permissions

Example:

```text
-rwxr-xr--
```

Breakdown:

```text
- rwx r-x r--
  │   │   │
  │   │   └── others
  │   └────── group
  └────────── owner
```

Permissions:

- `r` = read
- `w` = write
- `x` = execute

Numeric permissions:

- `r = 4`
- `w = 2`
- `x = 1`

Therefore:

```text
rwx = 7
rw- = 6
r-x = 5
r-- = 4
```

Example:

```bash
chmod 755 script.sh
```

Means:

- Owner = 7 = rwx
- Group = 5 = r-x
- Others = 5 = r-x

---

# 3.12 Windows CLI

Windows commonly provides:

- Command Prompt (`cmd`)
- PowerShell

Useful commands:

```powershell
dir
cd
mkdir
copy
move
del
type
whoami
ipconfig
ping
tracert
netstat
tasklist
taskkill
```

PowerShell is more powerful and object-oriented than traditional Command Prompt.

---

# 3.13 Operating system security

Important OS security concepts:

- Authentication
- Authorisation
- Permissions
- Least privilege
- Updates/patching
- Secure configuration
- Antivirus/EDR
- Logging
- Firewall
- Application control
- User separation

---

# 4. Software Basics

# 4.1 Data

Computers fundamentally process binary data.

Binary uses:

```text
0
1
```

These are **bits**.

---

# 4.2 Bit and byte

**Bit** = binary digit, either 0 or 1.

**Byte** = 8 bits.

Example:

```text
1 byte = 8 bits
```

---

# 4.3 Binary

Binary is base 2.

Each position represents a power of 2.

Example:

```text
128 64 32 16 8 4 2 1
```

Binary:

```text
10101010
```

= 170 decimal.

---

# 4.4 Decimal

Decimal is base 10.

Digits:

```text
0-9
```

---

# 4.5 Hexadecimal

Hexadecimal is base 16.

Digits:

```text
0-9
A-F
```

Where:

```text
A = 10
B = 11
C = 12
D = 13
E = 14
F = 15
```

Hex is common in cybersecurity.

Examples:

- Memory addresses
- File signatures
- Hashes
- MAC addresses
- Packet data

---

# 4.6 ASCII

**ASCII = American Standard Code for Information Interchange**

ASCII represents characters using numeric values.

Example:

```text
A = 65 decimal = 41 hex
```

---

# 4.7 Unicode

Unicode provides a much larger character system capable of representing characters from many writing systems.

UTF-8 is one of the most common Unicode encodings.

---

# 4.8 Encoding vs encryption vs hashing

This distinction is extremely important.

### Encoding

Changes data into another representation so it can be stored/transmitted.

It is **not intended to provide secrecy**.

Examples:

- Base64
- URL encoding

Base64 can be decoded without a secret key.

### Encryption

Transforms plaintext into ciphertext using an algorithm and key.

Purpose:

**Confidentiality**

Correct key/credentials are needed to decrypt.

### Hashing

Transforms input into a fixed-length digest.

Purpose:

- Integrity checking
- Password storage
- Identification

A secure cryptographic hash is designed to be computationally infeasible to reverse.

---

# 4.9 Base64

Base64 encodes binary data as text.

It commonly uses:

```text
A-Z
a-z
0-9
+
/
=
```

The `=` can appear as padding.

Important:

> Base64 is NOT encryption.

---

# 4.10 Python basics

**Python** is a high-level programming language widely used in cybersecurity.

Example:

```python
name = "Matteo"
print(name)
```

---

## Variables

```python
username = "admin"
age = 19
```

---

## Strings

```python
message = "hello"
```

---

## Integers

```python
number = 42
```

---

## Booleans

```python
True
False
```

---

## Lists

```python
ports = [22, 80, 443]
```

---

## Conditions

```python
if port == 443:
    print("HTTPS")
```

---

## Loops

```python
for port in ports:
    print(port)
```

---

## Functions

```python
def greet(name):
    return "Hello " + name
```

---

## Why Python matters in cybersecurity

Python can be used to:

- Automate repetitive tasks
- Parse logs
- Process files
- Make network requests
- Build tools
- Interact with APIs
- Analyse data
- Automate reconnaissance in authorised labs
- Prototype security scripts

You do not need to become a software engineer before learning cybersecurity, but basic scripting becomes very useful.

---

# 4.11 JavaScript

**JavaScript (JS)** is a programming language heavily used on websites.

It usually runs in the browser, but can also run on servers and other environments.

Cybersecurity relevance:

- Understand browser behaviour
- Understand client-side code
- Identify insecure logic
- Understand web applications
- Analyse DOM manipulation
- Understand XSS concepts later

---

# 4.12 SQL

**SQL = Structured Query Language**

SQL is used to interact with relational databases.

Common SQL concepts:

- Tables
- Rows
- Columns
- Records
- Queries
- Conditions
- Joins
- INSERT
- SELECT
- UPDATE
- DELETE

Example:

```sql
SELECT username FROM users;
```

With a condition:

```sql
SELECT username FROM users WHERE id = 1;
```

---

# 4.13 Database

A database stores and organises data.

### Table

A collection of related records.

### Row

One record.

### Column

A field/property of the record.

Example:

| id | username | role |
|---|---|---|
| 1 | alice | user |
| 2 | bob | admin |

---

# 4.14 Relational database

A relational database organises data into related tables.

Examples of database systems:

- MySQL
- PostgreSQL
- Microsoft SQL Server
- SQLite
- Oracle Database

---

# 5. Network Fundamentals

# 5.1 What is a network?

A network allows devices to communicate.

Examples:

- Home LAN
- Corporate network
- Internet
- Data centre
- Wi-Fi network

---

# 5.2 LAN

**LAN = Local Area Network**

A network covering a limited geographic area.

Example:

Your home network.

---

# 5.3 WAN

**WAN = Wide Area Network**

A network spanning larger geographic areas.

The internet is a global interconnected network, and many WANs connect networks together.

---

# 5.4 Internet vs World Wide Web

These are not the same.

### Internet

The global network infrastructure connecting networks and devices.

### WWW

**WWW = World Wide Web**

A service running on the internet that uses technologies such as HTTP/HTTPS, browsers, web servers and URLs.

Email, SSH and many other services use the internet without being the World Wide Web.

---

# 5.5 Network devices

### Switch

Connects devices inside a LAN and forwards Ethernet frames using MAC addresses.

### Router

Connects different networks and forwards packets using IP addresses.

### Access Point

Provides wireless network access.

### Firewall

Controls network traffic according to security rules.

### Modem

Converts/signals data for a particular access technology; often connects a local network to an ISP service.

---

# 5.6 ISP

**ISP = Internet Service Provider**

The company providing your internet connection.

---

# 5.7 IP address

**IP = Internet Protocol**

An IP address identifies a network interface/address at the network layer.

IPv4 example:

```text
192.168.1.10
```

IPv4 uses 32 bits.

IPv6 uses 128 bits.

IPv6 example:

```text
2001:db8::1
```

---

# 5.8 Private IPv4 ranges

RFC 1918 private ranges:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

These are commonly used inside private networks and are not directly routable across the public internet.

---

# 5.9 Loopback

IPv4 loopback:

```text
127.0.0.0/8
```

Most commonly:

```text
127.0.0.1
```

This refers back to the local machine.

IPv6 loopback:

```text
::1
```

---

# 5.10 Subnet

A subnet is a logical division of an IP network.

Example:

```text
192.168.1.0/24
```

The `/24` means 24 bits are the network portion.

Common subnet masks:

```text
/8  = 255.0.0.0
/16 = 255.255.0.0
/24 = 255.255.255.0
```

---

# 5.11 CIDR

**CIDR = Classless Inter-Domain Routing**

CIDR notation uses `/number`.

Example:

```text
192.168.1.0/24
```

The number indicates how many bits belong to the network prefix.

---

# 5.12 Default gateway

A default gateway is the router a device uses to reach destinations outside its local network.

Example:

```text
PC:      192.168.1.10
Gateway: 192.168.1.1
```

When the PC wants to communicate with an external network, it sends traffic to the gateway.

---

# 5.13 DHCP

**DHCP = Dynamic Host Configuration Protocol**

DHCP can automatically provide:

- IP address
- Subnet mask
- Default gateway
- DNS server information
- Lease duration

Typical DHCP process:

**DORA**

- Discover
- Offer
- Request
- Acknowledge

---

# 5.14 DNS

**DNS = Domain Name System**

DNS translates names into network information, most importantly IP addresses.

Example:

```text
example.com
```

can resolve to an IP address.

Common DNS record types:

### A

Maps a hostname to an IPv4 address.

### AAAA

Maps a hostname to an IPv6 address.

### CNAME

Alias for another hostname.

### MX

Mail server information.

### NS

Authoritative name server information.

### TXT

Text information, often used for verification and email security records.

---

# 5.15 MAC vs IP

### MAC

- Layer 2
- Local network delivery
- Associated with network interface
- Used in Ethernet frames

### IP

- Layer 3
- Routing between networks
- Logical addressing

Think:

**MAC = local delivery**

**IP = network-to-network routing**

---

# 5.16 ARP

**ARP = Address Resolution Protocol**

ARP helps IPv4 devices discover the MAC address associated with an IP address on the local network.

Example:

PC knows:

```text
192.168.1.1
```

but needs the local Ethernet destination MAC.

It can send an ARP request asking who owns that IP.

---

# 5.17 ICMP

**ICMP = Internet Control Message Protocol**

Used for network control, diagnostics and error reporting.

`ping` commonly uses ICMP Echo Request/Echo Reply.

Important:

ICMP is not TCP or UDP.

---

# 5.18 TCP

**TCP = Transmission Control Protocol**

TCP provides reliable, connection-oriented communication.

Important characteristics:

- Connection-oriented
- Reliable delivery
- Ordered data
- Retransmission
- Flow control
- Congestion control

---

# 5.19 TCP three-way handshake

Simplified:

```text
Client                 Server

SYN ------------------>

      <---------------- SYN-ACK

ACK ------------------>
```

Meaning:

1. Client sends SYN.
2. Server responds SYN-ACK.
3. Client sends ACK.

After this, the TCP connection can carry application data.

---

# 5.20 UDP

**UDP = User Datagram Protocol**

UDP is connectionless and has less overhead than TCP.

It does not provide TCP-style guaranteed delivery or ordering.

Common uses:

- DNS
- Streaming
- VoIP
- Gaming
- DHCP

---

# 5.21 TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No built-in delivery guarantee |
| Ordered | No built-in ordering |
| More overhead | Less overhead |
| Uses handshake | No TCP-style handshake |
| Example: HTTPS | Example: DNS |

---

# 5.22 Port

A port identifies a service/application endpoint on a host.

Ports range from:

```text
0–65535
```

Common ports:

| Port | Protocol/Service | Typical use |
|---:|---|---|
| 20/21 | FTP | File Transfer Protocol |
| 22 | SSH | Secure Shell |
| 23 | Telnet | Remote terminal |
| 25 | SMTP | Email transfer |
| 53 | DNS | Name resolution |
| 67/68 | DHCP | Address configuration |
| 80 | HTTP | Web |
| 110 | POP3 | Email |
| 123 | NTP | Time synchronisation |
| 143 | IMAP | Email |
| 443 | HTTPS | Encrypted web |
| 445 | SMB | Windows file sharing |
| 3389 | RDP | Remote Desktop Protocol |

Port numbers alone do not guarantee what service is actually running.

---

# 5.23 Socket

A socket is an endpoint for network communication.

A simplified TCP connection can be identified by:

- Source IP
- Source port
- Destination IP
- Destination port
- Protocol

---

# 5.24 OSI model

**OSI = Open Systems Interconnection**

The OSI model has 7 layers.

```text
7 Application
6 Presentation
5 Session
4 Transport
3 Network
2 Data Link
1 Physical
```

Mnemonic:

**All People Seem To Need Data Processing**

---

## Layer 7 — Application

Network services/applications.

Examples:

- HTTP
- DNS
- SMTP
- FTP
- SSH

---

## Layer 6 — Presentation

Data representation, encoding, encryption and compression concepts.

---

## Layer 5 — Session

Manages communication sessions/connections between applications.

---

## Layer 4 — Transport

End-to-end transport.

Examples:

- TCP
- UDP

---

## Layer 3 — Network

Logical addressing and routing.

Example:

- IP

---

## Layer 2 — Data Link

Local network delivery.

Examples:

- Ethernet
- MAC addressing
- ARP-related local network operation

---

## Layer 1 — Physical

Actual transmission of bits through physical/electrical/radio media.

Examples:

- Ethernet cable
- Fibre
- Radio waves

---

# 5.25 Packets vs frames

A **packet** is commonly associated with Layer 3.

A **frame** is associated with Layer 2.

Simplified:

```text
Frame
└── Packet
    └── TCP/UDP segment
        └── Application data
```

The exact terminology can vary depending on protocol.

---

# 5.26 Encapsulation

When data moves down the network stack, each layer can add its own header.

Simplified:

```text
Application data
↓
TCP segment
↓
IP packet
↓
Ethernet frame
↓
Bits
```

At the destination, the process is reversed:

**Decapsulation**

---

# 5.27 Routing

Routing determines where packets should go.

A router examines the destination IP and uses its routing table.

Example:

```text
Destination        Next Hop
192.168.1.0/24     directly connected
0.0.0.0/0          ISP gateway
```

---

# 5.28 NAT

**NAT = Network Address Translation**

NAT changes network addressing information as traffic passes through a device.

Common home setup:

```text
Private devices
192.168.x.x
     ↓
Router/NAT
     ↓
Public IP
     ↓
Internet
```

NAT helps conserve IPv4 addresses and is common in home networks.

---

# 5.29 Port forwarding

Port forwarding maps traffic arriving at a router to an internal device/service.

Example:

```text
Internet
   ↓
Public IP:443
   ↓
Router
   ↓
192.168.1.50:443
```

Port forwarding is different from a firewall.

- Port forwarding decides where matching traffic goes.
- Firewall rules decide whether traffic is allowed/blocked.

---

# 5.30 VPN

**VPN = Virtual Private Network**

A VPN creates an encrypted/tunnelled connection over another network.

Common uses:

- Secure remote access
- Connecting branch networks
- Protecting traffic on untrusted networks
- Accessing private resources

---

# 5.31 PPP

**PPP = Point-to-Point Protocol**

PPP is a Data Link layer protocol historically used for direct point-to-point connections.

It can provide:

- Framing
- Link establishment
- Authentication support
- Network-layer protocol configuration

PPP itself is not "the VPN". It can be used as part of technologies that establish point-to-point links.

### PPPoE

**PPPoE = Point-to-Point Protocol over Ethernet**

It carries PPP over Ethernet and has historically been used by some broadband providers.

---

# 5.32 IPsec

**IPsec = Internet Protocol Security**

IPsec is a suite of protocols/standards used to secure IP communications.

It can provide:

- Confidentiality
- Integrity
- Authentication
- Anti-replay protection

Important concepts:

### AH

**AH = Authentication Header**

Provides authentication/integrity-related protection but does not provide encryption of the payload.

### ESP

**ESP = Encapsulating Security Payload**

Can provide encryption, integrity and authentication.

ESP is much more commonly encountered for encrypted IPsec VPN traffic.

### IKE

**IKE = Internet Key Exchange**

Used to negotiate security parameters and keys.

Modern deployments commonly use **IKEv2**.

### Tunnel mode

Protects the original IP packet by encapsulating it inside another IP packet.

Common in site-to-site VPNs.

### Transport mode

Protects the payload of an IP packet while retaining the original IP header.

---

# 5.33 Firewall

A firewall controls network traffic according to rules.

Rules can consider:

- Source IP
- Destination IP
- Source port
- Destination port
- Protocol
- Connection state
- Application/context, depending on firewall type

### Stateless firewall

Treats packets largely independently.

### Stateful firewall

Tracks connection state and can make decisions based on the state of a connection.

---

# 5.34 IDS and IPS

**IDS = Intrusion Detection System**

Detects suspicious activity and generates alerts.

**IPS = Intrusion Prevention System**

Can detect and actively block/prevent suspicious activity.

Simple difference:

```text
IDS → detect/alert
IPS → detect + prevent/block
```

---

# 6. How The Web Works

# 6.1 Web request flow

When visiting:

```text
https://example.com
```

A simplified flow is:

1. Browser interprets the URL.
2. DNS resolves the hostname.
3. Device connects to the destination IP.
4. TCP connection may be established.
5. TLS negotiation occurs for HTTPS.
6. Browser sends an HTTP request.
7. Web server/application processes it.
8. Server sends an HTTP response.
9. Browser renders the content.

---

# 6.2 URL

**URL = Uniform Resource Locator**

Example:

```text
https://example.com:443/login?user=alice#profile
```

Parts:

- Scheme: `https`
- Hostname: `example.com`
- Port: `443`
- Path: `/login`
- Query: `user=alice`
- Fragment: `profile`

---

# 6.3 HTTP

**HTTP = Hypertext Transfer Protocol**

HTTP is an application-layer protocol used for web communication.

Common methods:

### GET

Retrieve a resource.

### POST

Submit data/create something.

### PUT

Replace/update a resource.

### PATCH

Partially update a resource.

### DELETE

Delete a resource.

### HEAD

Like GET but normally returns headers without the response body.

---

# 6.4 HTTP status codes

### 1xx

Informational.

### 2xx

Success.

Common:

```text
200 OK
201 Created
204 No Content
```

### 3xx

Redirection.

Common:

```text
301 Moved Permanently
302 Found
304 Not Modified
```

### 4xx

Client-side/request errors.

Common:

```text
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
405 Method Not Allowed
```

### 5xx

Server-side errors.

Common:

```text
500 Internal Server Error
502 Bad Gateway
503 Service Unavailable
```

---

# 6.5 HTTP request

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

A request commonly contains:

- Method
- Path
- HTTP version
- Headers
- Optional body

---

# 6.6 HTTP response

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234
```

Then the response body.

---

# 6.7 Cookies

A cookie is data stored by the browser and sent with matching requests.

Cookies can be used for:

- Sessions
- Preferences
- Tracking
- Authentication state

Important cookie security attributes:

### Secure

Cookie should only be sent over HTTPS.

### HttpOnly

JavaScript cannot normally read the cookie through `document.cookie`.

### SameSite

Controls cross-site cookie sending behaviour.

---

# 6.8 Sessions

HTTP itself is fundamentally stateless.

Applications often create a session so the server can remember a user between requests.

Example:

```text
Login
 ↓
Server creates session
 ↓
Browser receives session cookie
 ↓
Browser sends cookie on future requests
 ↓
Server identifies session
```

If a session token is stolen, an attacker may be able to impersonate the user.

---

# 6.9 HTTPS

**HTTPS = Hypertext Transfer Protocol Secure**

HTTPS means HTTP is transported through a secure TLS connection.

It provides protection such as:

- Confidentiality
- Integrity
- Server authentication

---

# 6.10 TLS

**TLS = Transport Layer Security**

TLS protects network communication.

It is used by:

- HTTPS
- Secure email protocols
- Many APIs
- VPN-related technologies
- Other encrypted application protocols

SSL is the older predecessor. Modern systems use TLS.

---

# 6.11 Certificates

A TLS certificate helps authenticate the identity of a server.

A certificate can contain:

- Domain names
- Public key
- Issuer
- Validity dates
- Signature
- Other metadata

### CA

**CA = Certificate Authority**

A trusted organisation that signs certificates.

Examples of certificate-related concepts:

- Root CA
- Intermediate CA
- Server certificate

---

# 6.12 Public key cryptography

Public-key cryptography uses a key pair:

```text
Public key
Private key
```

The public key can be shared.

The private key must remain secret.

Used for:

- Encryption
- Digital signatures
- Key exchange

---

# 6.13 Symmetric encryption

Uses the same secret key to encrypt/decrypt data.

Advantages:

- Fast
- Efficient for large amounts of data

Problem:

- Securely sharing the secret key.

Examples:

- AES

---

# 6.14 Asymmetric encryption

Uses public/private key pairs.

Advantages:

- Helps solve key exchange/authentication problems.

Disadvantage:

- Generally slower than symmetric encryption.

In real systems, symmetric and asymmetric cryptography are often combined.

---

# 6.15 DNS resolution

Simplified:

```text
Browser
  ↓
DNS resolver
  ↓
Root DNS
  ↓
TLD DNS
  ↓
Authoritative DNS
  ↓
IP address
```

In reality, caching can make this process much shorter.

---

# 6.16 TLD

**TLD = Top-Level Domain**

Examples:

```text
.com
.org
.net
.be
.uk
```

---

# 6.17 Domain vs hostname

A domain identifies a namespace.

A hostname identifies a specific host within a domain.

Example:

```text
www.example.com
```

`www` can be the hostname/subdomain label.

---

# 6.18 Web server

A web server receives HTTP requests and returns responses.

Examples of web server software:

- Apache HTTP Server
- Nginx
- Microsoft IIS

A web application may run behind the web server.

---

# 6.19 Web application

A web application is software accessed through the web.

Examples:

- Online banking
- Webmail
- E-commerce
- Social media
- Admin dashboards

A modern web application may contain:

```text
Browser
   ↓
Web server
   ↓
Application
   ↓
Database
```

---

# 6.20 Frontend vs backend

### Frontend

Runs largely in the user's browser.

Common technologies:

- HTML
- CSS
- JavaScript

### Backend

Runs on the server.

May contain:

- Application logic
- Authentication
- APIs
- Database interaction

---

# 6.21 HTML

**HTML = HyperText Markup Language**

HTML defines the structure of web pages.

Example:

```html
<h1>Hello</h1>
<p>Welcome.</p>
```

HTML is not a programming language in the traditional sense; it is a markup language.

---

# 6.22 CSS

**CSS = Cascading Style Sheets**

CSS controls presentation/style.

Examples:

- Colours
- Layout
- Fonts
- Spacing
- Responsive design

---

# 6.23 JavaScript in the browser

JavaScript can:

- Modify the DOM
- Handle user events
- Make HTTP requests
- Change page content
- Communicate with APIs

**DOM = Document Object Model**

The DOM represents the web page as a structure that JavaScript can manipulate.

---

# 6.24 API

**API = Application Programming Interface**

An API defines how software components communicate.

A web API commonly uses HTTP.

Example:

```http
GET /api/users/123
```

Could return JSON:

```json
{
  "id": 123,
  "username": "alice"
}
```

---

# 6.25 JSON

**JSON = JavaScript Object Notation**

A common data format.

Example:

```json
{
  "username": "alice",
  "role": "admin"
}
```

JSON is widely used by APIs.

---

# 7. Attacks and Defenses

# 7.1 CIA Triad

The **CIA Triad** is one of the most important security models.

CIA means:

- Confidentiality
- Integrity
- Availability

---

## Confidentiality

Only authorised people/systems can access information.

Controls:

- Encryption
- Access control
- Authentication
- Permissions

---

## Integrity

Data remains accurate and is not improperly modified.

Controls:

- Hashing
- Digital signatures
- Access controls
- File integrity monitoring

---

## Availability

Systems/data remain accessible when needed.

Controls:

- Backups
- Redundancy
- Failover
- DDoS protection
- Disaster recovery

---

# 7.2 Authentication

**Authentication = proving who you are.**

Examples:

- Password
- Security key
- Fingerprint
- Certificate

---

# 7.3 Authorisation

**Authorisation = determining what you are allowed to do.**

Example:

You authenticate as Alice.

The system authorises Alice to read invoices but not delete them.

---

# 7.4 Accounting

**Accounting** means recording what users/resources did.

Examples:

- Login logs
- File access logs
- Administrative actions

This is often discussed as part of AAA.

---

# 7.5 AAA

**AAA = Authentication, Authorisation, Accounting**

Sometimes the final A is described as **Auditing** depending on context.

---

# 7.6 MFA

**MFA = Multi-Factor Authentication**

Uses multiple authentication factors.

Common factor categories:

1. Something you know
2. Something you have
3. Something you are

Example:

Password + hardware security key.

---

# 7.7 Least privilege

Users/processes should receive only the privileges required to perform their tasks.

This reduces the potential impact of compromise.

---

# 7.8 Defence in depth

Do not rely on one security control.

Use multiple layers.

Example:

```text
User
 ↓
MFA
 ↓
Firewall
 ↓
Network segmentation
 ↓
EDR
 ↓
Application controls
 ↓
Logging/SIEM
 ↓
Incident response
```

If one control fails, another can still help.

---

# 7.9 Threat

A **threat** is something capable of causing harm.

Examples:

- Attacker
- Malware
- Insider
- Natural disaster

---

# 7.10 Vulnerability

A **vulnerability** is a weakness that could be exploited.

Examples:

- Unpatched software
- Weak password
- Misconfigured server
- Insecure code

---

# 7.11 Exploit

An **exploit** is a technique/code/process used to take advantage of a vulnerability.

---

# 7.12 Risk

A simplified model:

```text
Risk ≈ Likelihood × Impact
```

Example:

A critical vulnerability exposed to the internet may have high risk because exploitation could be likely and impact could be severe.

---

# 7.13 Attack surface

The **attack surface** is the collection of exposed points through which an attacker might interact with a system.

Examples:

- Open ports
- Web applications
- APIs
- VPN gateways
- Email
- Cloud services
- User accounts

Reducing unnecessary exposure reduces attack surface.

---

# 7.14 Reconnaissance

**Recon = Reconnaissance**

Gathering information about a target.

Examples:

- Domains
- IP ranges
- Technologies
- Public services
- Employees
- Public documents

Recon can be:

### Passive

Collect information without directly interacting with the target infrastructure.

### Active

Directly interact with target systems.

Always have authorisation before active testing.

---

# 7.15 Vulnerability scanning

Automated examination for known weaknesses.

A scanner may look for:

- Outdated software
- Known CVEs
- Weak configurations
- Open services

---

# 7.16 CVE

**CVE = Common Vulnerabilities and Exposures**

A public identifier for a specific vulnerability.

Example format:

```text
CVE-2026-12345
```

---

# 7.17 CVSS

**CVSS = Common Vulnerability Scoring System**

A scoring system used to communicate vulnerability severity.

A high score generally indicates greater potential severity, but real-world risk also depends on context.

---

# 7.18 Common attack categories

## Brute force

Trying many possible credentials/values.

## Credential stuffing

Trying username/password combinations leaked from other services.

## Phishing

Tricking users into revealing information or performing actions.

## Social engineering

Manipulating people rather than only exploiting technical weaknesses.

## Malware

Using malicious software.

## Denial of Service

Attempting to make a service unavailable.

## DDoS

**Distributed Denial of Service**

A DoS attack originating from many systems.

---

# 7.19 SQL Injection

**SQLi = SQL Injection**

Occurs when untrusted input is improperly incorporated into SQL queries.

Conceptually:

```text
User input
   ↓
Application
   ↓
Unsafe SQL query
   ↓
Database interprets attacker-controlled SQL
```

Defence:

- Parameterised queries
- Prepared statements
- Input validation
- Least-privilege database accounts

Do not rely only on filtering strings.

---

# 7.20 XSS

**XSS = Cross-Site Scripting**

A web vulnerability where attacker-controlled content can cause unintended script execution in another user's browser.

Main categories:

- Reflected XSS
- Stored XSS
- DOM-based XSS

Possible impact:

- Session abuse
- Account actions
- Data theft
- Page manipulation

Defences include:

- Context-aware output encoding
- Safe input handling
- Content Security Policy
- Secure cookie settings
- Avoiding unsafe DOM APIs

---

# 7.21 CSRF

**CSRF = Cross-Site Request Forgery**

An attacker tricks a victim's browser into making an unwanted request to a site where the victim is authenticated.

Defences:

- CSRF tokens
- SameSite cookies
- Origin/Referer validation where appropriate
- Re-authentication for sensitive actions

---

# 7.22 Command Injection

Occurs when untrusted input becomes part of an operating system command.

Defences:

- Avoid shell execution when possible
- Use safe APIs
- Strict input validation
- Least privilege
- Proper escaping where unavoidable

---

# 7.23 Directory traversal

A vulnerability where an attacker manipulates file paths to access files outside the intended directory.

Common dangerous pattern:

```text
../
```

Defences:

- Canonicalise paths
- Restrict allowed paths
- Use safe file APIs
- Enforce access controls

---

# 7.24 Privilege escalation

Increasing privileges beyond those originally granted.

### Vertical privilege escalation

Example:

Normal user → Administrator/root

### Horizontal privilege escalation

Example:

User A → User B with similar privilege level

---

# 7.25 Misconfiguration

A system can be vulnerable without a software bug.

Examples:

- Default passwords
- Excessive permissions
- Unnecessary open ports
- Public cloud storage
- Debug mode enabled
- Weak firewall rules

---

# 7.26 Patching

A patch is an update that fixes bugs/security issues or improves software.

Good security practice:

- Track assets
- Track software versions
- Prioritise critical vulnerabilities
- Test updates
- Deploy patches
- Verify deployment

---

# 7.27 Backups

A backup is a separate copy of data.

Good backup concepts:

- Multiple copies
- Different storage media
- At least one copy isolated/offline where appropriate
- Regular testing
- Access control
- Encryption

A backup that has never been tested is not something you should blindly trust.

---

# 8. Cryptography Fundamentals

# 8.1 Plaintext

Original readable data.

Example:

```text
HELLO
```

# 8.2 Ciphertext

Encrypted output.

Example:

```text
x9A...
```

# 8.3 Key

Secret/value used by cryptographic algorithms.

---

# 8.4 Symmetric cryptography

Same secret key used for encryption/decryption.

Example:

**AES = Advanced Encryption Standard**

---

# 8.5 Asymmetric cryptography

Uses public/private keys.

Examples:

- RSA
- ECC

**RSA = Rivest–Shamir–Adleman**

**ECC = Elliptic Curve Cryptography**

---

# 8.6 Hashing

A hash function produces a digest.

Examples:

- SHA-256
- SHA-3

**SHA = Secure Hash Algorithm**

Example:

```text
input → SHA-256 → fixed-length digest
```

Hashing is not encryption.

---

# 8.7 Password hashing

Passwords should not normally be stored as plaintext.

Modern password storage uses dedicated password hashing/KDF algorithms such as:

- Argon2
- bcrypt
- scrypt

A **salt** is random data added to each password before hashing.

Purpose:

- Makes identical passwords produce different stored hashes
- Makes precomputed rainbow-table attacks less useful

---

# 8.8 Digital signature

A digital signature can provide:

- Authenticity
- Integrity
- Non-repudiation properties depending on implementation/legal context

A private key signs; the corresponding public key verifies.

---

# 8.9 Nonce

**Nonce = Number used once**

A nonce is a value intended to be unique for a particular cryptographic operation/protocol context.

Never assume every nonce is secret. Uniqueness requirements depend on the algorithm.

---

# 8.10 IV

**IV = Initialization Vector**

A value used by certain encryption modes.

An IV does not necessarily need to be secret, but requirements such as uniqueness/unpredictability depend on the algorithm/mode.

---

# 8.11 PKI

**PKI = Public Key Infrastructure**

A framework for managing public-key cryptography and certificates.

Important components:

- Certificates
- Certificate Authorities
- Public/private keys
- Trust chains
- Certificate validation

---

# 8.12 TLS handshake — simplified

A simplified modern TLS connection involves:

1. Client proposes supported cryptographic options.
2. Server selects parameters.
3. Server provides certificate.
4. Client validates certificate.
5. Key agreement occurs.
6. Both sides derive session keys.
7. Encrypted application traffic begins.

The exact handshake differs between TLS versions and configurations.

---

# 9. Important abbreviations — master glossary

| Abbreviation | Full meaning | What it means |
|---|---|---|
| ACL | Access Control List | Rules controlling access/traffic |
| AES | Advanced Encryption Standard | Symmetric encryption standard |
| API | Application Programming Interface | Interface for software communication |
| ARP | Address Resolution Protocol | Maps IPv4 addresses to MAC addresses locally |
| ASCII | American Standard Code for Information Interchange | Character encoding |
| BYOD | Bring Your Own Device | Personal devices used in an organisation |
| CA | Certificate Authority | Issues/signs certificates |
| CIA | Confidentiality, Integrity, Availability | Core security objectives |
| CLI | Command-Line Interface | Text-based system interface |
| CIDR | Classless Inter-Domain Routing | IP prefix notation/routing |
| CPU | Central Processing Unit | Executes instructions |
| CSRF | Cross-Site Request Forgery | Forces unwanted authenticated requests |
| CVE | Common Vulnerabilities and Exposures | Vulnerability identifier |
| CVSS | Common Vulnerability Scoring System | Vulnerability severity scoring |
| DHCP | Dynamic Host Configuration Protocol | Automatically configures IP settings |
| DFIR | Digital Forensics and Incident Response | Forensics + incident response |
| DDoS | Distributed Denial of Service | DoS from many systems |
| DNS | Domain Name System | Resolves names to network information |
| DOM | Document Object Model | Browser representation of a webpage |
| DoS | Denial of Service | Makes service unavailable |
| EDR | Endpoint Detection and Response | Endpoint monitoring/detection |
| ECC | Elliptic Curve Cryptography | Public-key cryptography |
| ESP | Encapsulating Security Payload | IPsec security protocol |
| FTP | File Transfer Protocol | File transfer |
| GPU | Graphics Processing Unit | Parallel/graphics processor |
| HTTP | Hypertext Transfer Protocol | Web protocol |
| HTTPS | Hypertext Transfer Protocol Secure | HTTP over TLS |
| ICMP | Internet Control Message Protocol | Network diagnostics/control |
| IDS | Intrusion Detection System | Detects suspicious activity |
| IKE | Internet Key Exchange | Negotiates IPsec security |
| IP | Internet Protocol | Network addressing/routing |
| IPS | Intrusion Prevention System | Detects and blocks threats |
| IPsec | Internet Protocol Security | Secures IP traffic |
| ISP | Internet Service Provider | Provides internet access |
| LAN | Local Area Network | Local network |
| MAC | Media Access Control | Layer 2 addressing |
| MFA | Multi-Factor Authentication | Multiple authentication factors |
| NAT | Network Address Translation | Translates network addresses |
| NIC | Network Interface Controller | Network hardware/interface |
| NTP | Network Time Protocol | Time synchronisation |
| OS | Operating System | Manages hardware/software |
| OSI | Open Systems Interconnection | Seven-layer networking model |
| P2P | Peer-to-Peer | Distributed peer communication |
| PKI | Public Key Infrastructure | Certificate/key trust framework |
| PPP | Point-to-Point Protocol | Point-to-point link protocol |
| PPPoE | Point-to-Point Protocol over Ethernet | PPP over Ethernet |
| RDP | Remote Desktop Protocol | Remote Windows desktop |
| RAT | Remote Access Trojan | Malware providing remote access |
| RFC | Request for Comments | Internet standards/document series |
| RSA | Rivest–Shamir–Adleman | Public-key cryptography |
| SaaS | Software as a Service | Complete software delivered as service |
| SIEM | Security Information and Event Management | Central security logging/analysis |
| SMTP | Simple Mail Transfer Protocol | Email transfer |
| SQL | Structured Query Language | Database query language |
| SQLi | SQL Injection | SQL injection vulnerability |
| SSH | Secure Shell | Secure remote administration |
| TCP | Transmission Control Protocol | Reliable transport protocol |
| TLD | Top-Level Domain | .com, .org, .be, etc. |
| TLS | Transport Layer Security | Cryptographic transport security |
| UDP | User Datagram Protocol | Connectionless transport |
| URL | Uniform Resource Locator | Web/resource address |
| VM | Virtual Machine | Virtual computer |
| VPN | Virtual Private Network | Encrypted/tunnelled network connection |
| WAN | Wide Area Network | Large-area network |
| XSS | Cross-Site Scripting | Browser script injection vulnerability |

---

# 10. Ports — quick memory table

| Port | Service | Remember |
|---:|---|---|
| 20/21 | FTP | File transfer |
| 22 | SSH | Secure remote shell |
| 23 | Telnet | Insecure remote shell |
| 25 | SMTP | Sending/transferring email |
| 53 | DNS | Names → IP information |
| 67/68 | DHCP | Automatic IP configuration |
| 80 | HTTP | Web |
| 110 | POP3 | Email |
| 123 | NTP | Time |
| 143 | IMAP | Email |
| 443 | HTTPS | Secure web |
| 445 | SMB | Windows file sharing |
| 3389 | RDP | Windows remote desktop |

**Important:** A port number does not prove the identity of the service. Always verify what is actually listening.

---

# 11. Security concepts I should be able to explain without notes

Before moving beyond Pre Security, I should be able to explain:

- What a computer is
- CPU vs RAM vs storage
- What an operating system does
- What a process is
- What a user and privilege are
- Linux filesystem basics
- Linux CLI basics
- Windows CLI basics
- File permissions
- Binary
- Decimal
- Hexadecimal
- ASCII
- Unicode
- Encoding
- Encryption
- Hashing
- Python basics
- JavaScript basics
- SQL basics
- Client/server
- LAN/WAN
- MAC address
- IPv4/IPv6
- Private IP ranges
- Subnets
- CIDR
- Default gateway
- DHCP
- DNS
- ARP
- ICMP
- TCP
- UDP
- Ports
- Sockets
- OSI model
- Packets
- Frames
- Encapsulation
- Routing
- NAT
- Port forwarding
- VPN
- PPP
- IPsec
- HTTP
- HTTPS
- TLS
- URL
- Cookies
- Sessions
- Web servers
- APIs
- JSON
- CIA triad
- Authentication
- Authorisation
- Accounting
- MFA
- Least privilege
- Defence in depth
- Threat
- Vulnerability
- Exploit
- Risk
- Attack surface
- Reconnaissance
- Malware
- SQL injection
- XSS
- CSRF
- Privilege escalation
- Firewalls
- IDS/IPS
- Basic cryptography

---

# 12. Mental models that make cybersecurity easier

## 12.1 When you see an IP

Ask:

1. Is it IPv4 or IPv6?
2. Is it private or public?
3. What network/subnet is it in?
4. What is the gateway?
5. What protocol is being used?
6. What port is involved?
7. What service is listening?
8. Is traffic allowed by the firewall?

---

## 12.2 When you see a port

Ask:

1. TCP or UDP?
2. What service normally uses it?
3. Is the service actually running?
4. Is it exposed internally or externally?
5. What software/version is behind it?
6. Is it authenticated?
7. Is it encrypted?
8. Is it vulnerable/misconfigured?

---

## 12.3 When you see a website

Think:

```text
Domain
 ↓
DNS
 ↓
IP
 ↓
TCP/UDP
 ↓
Port
 ↓
TLS (if HTTPS)
 ↓
HTTP
 ↓
Web server
 ↓
Application
 ↓
Database
```

---

## 12.4 When investigating a suspicious login

Think:

```text
Who?
When?
From where?
Which IP?
Which device?
Which account?
Successful or failed?
What happened immediately afterwards?
Were privileges changed?
Were files accessed?
```

---

# 13. Useful commands to remember

## Linux networking

```bash
ip addr
ip route
ss -tuln
ping 1.1.1.1
traceroute example.com
curl https://example.com
```

## DNS

```bash
nslookup example.com
dig example.com
```

## Processes

```bash
ps aux
top
```

## Identity

```bash
whoami
id
```

## Files

```bash
pwd
ls -la
find .
cat file.txt
grep "text" file.txt
```

## Windows

```powershell
ipconfig
ping 1.1.1.1
tracert example.com
netstat -ano
tasklist
whoami
```

---

# 14. How concepts connect

This is the most important part.

Imagine you open:

```text
https://example.com
```

### Step 1 — URL

The browser sees the hostname:

```text
example.com
```

### Step 2 — DNS

DNS finds an IP address.

### Step 3 — Routing

Your computer determines whether the destination is local or remote.

### Step 4 — Gateway

For an external destination, traffic normally goes to the default gateway.

### Step 5 — Network

The packet travels through routers.

### Step 6 — TCP

For traditional HTTPS over TCP, a TCP connection is established.

### Step 7 — TLS

TLS protects the HTTP communication.

### Step 8 — HTTP

The browser sends a request such as:

```http
GET / HTTP/1.1
Host: example.com
```

### Step 9 — Server

The server/application processes the request.

### Step 10 — Response

The server sends something like:

```http
HTTP/1.1 200 OK
```

with content.

### Step 11 — Browser

The browser processes HTML/CSS/JavaScript and displays the result.

Now cybersecurity questions can be asked at every stage:

- DNS spoofing?
- Routing attacks?
- Packet interception?
- Weak TLS?
- Bad HTTP security?
- Session theft?
- SQL injection?
- XSS?
- Vulnerable server?
- Misconfigured firewall?

That is why Pre Security matters.

---

# 15. Common mistakes beginners make

## Mistake 1: Thinking cybersecurity = hacking

Cybersecurity includes both offensive and defensive work.

## Mistake 2: Memorising commands without understanding them

Understand what a command does before trying to memorise syntax.

## Mistake 3: Confusing IP and MAC

IP = Layer 3 logical address.

MAC = Layer 2 local network address.

## Mistake 4: Thinking Base64 is encryption

It is encoding.

## Mistake 5: Thinking hashing can simply be decrypted

Cryptographic hashing is designed as a one-way transformation.

## Mistake 6: Thinking HTTPS means the website itself is safe

HTTPS protects communication; it does not guarantee that the application has no vulnerabilities.

## Mistake 7: Thinking a port equals a service

Port 443 normally suggests HTTPS, but a system can run different services on different ports.

## Mistake 8: Running security tools against random public systems

Only test systems you are authorised to test.

## Mistake 9: Skipping networking

Networking is one of the most important foundations for both offensive and defensive security.

---

# 16. What Pre Security does NOT make me yet

Completing Pre Security does **not** mean I am already a professional penetration tester.

It gives me the foundation needed to understand more advanced training.

I still need to learn things such as:

- Advanced Linux
- Windows internals
- Active Directory
- Enumeration
- Nmap
- Web application security
- Burp Suite
- Exploitation
- Privilege escalation
- Password attacks
- Network attacks
- Python scripting
- PowerShell
- Security tooling
- Vulnerability research
- Cloud security
- Detection engineering
- Incident response

Depending on the career path, I will specialise later.

---

# 17. Suggested next learning direction

After Pre Security, the next logical TryHackMe foundation is **Cyber Security 101 (SEC1)**.

After that, choose a direction.

### If I want penetration testing

Focus on:

```text
Pre Security
↓
Cyber Security 101
↓
Jr Penetration Tester
↓
Web application security
↓
More advanced pentesting/red teaming
```

### If I want SOC/defensive security

```text
Pre Security
↓
Cyber Security 101
↓
SOC Level 1
↓
SOC Level 2
↓
Specialisation
```

### If I want security engineering

```text
Pre Security
↓
Cyber Security 101
↓
Security Engineer
↓
Cloud / DevSecOps / infrastructure security
```

---

# 18. My Pre Security revision checklist

- [ ] I understand CPU, RAM, storage and motherboard basics.
- [ ] I understand client/server architecture.
- [ ] I understand virtual machines and hypervisors.
- [ ] I understand IaaS, PaaS and SaaS.
- [ ] I understand what an operating system does.
- [ ] I can navigate Linux using the CLI.
- [ ] I understand Linux permissions.
- [ ] I understand basic Windows CLI commands.
- [ ] I understand binary, decimal and hexadecimal.
- [ ] I understand encoding vs encryption vs hashing.
- [ ] I understand basic Python syntax.
- [ ] I understand basic JavaScript.
- [ ] I understand basic SQL.
- [ ] I understand LAN/WAN.
- [ ] I understand IP addresses and subnets.
- [ ] I understand MAC addresses.
- [ ] I understand DHCP.
- [ ] I understand DNS.
- [ ] I understand ARP.
- [ ] I understand TCP vs UDP.
- [ ] I understand ports.
- [ ] I can explain the OSI model.
- [ ] I understand packets vs frames.
- [ ] I understand routing.
- [ ] I understand NAT.
- [ ] I understand port forwarding.
- [ ] I understand VPN basics.
- [ ] I understand PPP.
- [ ] I understand IPsec basics.
- [ ] I understand HTTP.
- [ ] I understand HTTPS.
- [ ] I understand TLS.
- [ ] I understand URLs.
- [ ] I understand cookies and sessions.
- [ ] I understand APIs and JSON.
- [ ] I understand the CIA triad.
- [ ] I understand authentication vs authorisation.
- [ ] I understand MFA.
- [ ] I understand least privilege.
- [ ] I understand threats, vulnerabilities and exploits.
- [ ] I understand risk.
- [ ] I understand attack surface.
- [ ] I understand basic SQL injection.
- [ ] I understand basic XSS.
- [ ] I understand basic CSRF.
- [ ] I understand privilege escalation.
- [ ] I understand firewalls.
- [ ] I understand IDS vs IPS.
- [ ] I understand symmetric vs asymmetric cryptography.
- [ ] I understand hashing.
- [ ] I understand certificates and CAs.
- [ ] I understand what offensive security is.
- [ ] I understand what defensive security is.
- [ ] I understand what a SOC does.
- [ ] I understand the basic idea of DFIR.
- [ ] I understand why authorisation matters when hacking.

---

# 19. One-page emergency refresher

If I forget everything, remember this:

```text
COMPUTER
CPU = executes instructions
RAM = temporary working memory
STORAGE = persistent data
OS = manages hardware/software
PROCESS = running program

NETWORK
MAC = Layer 2 local address
IP = Layer 3 logical address
TCP = reliable connection-oriented transport
UDP = lightweight connectionless transport
PORT = service endpoint
DNS = name → IP/network information
DHCP = automatic network configuration
ARP = IPv4 → MAC on local network
ROUTER = connects/routs between networks
SWITCH = connects devices in a LAN
FIREWALL = controls traffic
VPN = protected/tunnelled connection

WEB
URL = resource address
DNS = finds IP
HTTPS = HTTP protected by TLS
HTTP = web communication
COOKIE = browser-stored data
SESSION = server-side/user state
API = software communication interface
JSON = common data format

SECURITY
CIA = Confidentiality + Integrity + Availability
AUTHENTICATION = who are you?
AUTHORISATION = what can you do?
MFA = multiple factors
VULNERABILITY = weakness
EXPLOIT = method of abusing weakness
THREAT = potential source of harm
RISK = likelihood × impact
IDS = detect
IPS = detect + prevent
SIEM = collect/analyse security events
EDR = monitor/respond on endpoints

CRYPTO
ENCODING ≠ ENCRYPTION
HASHING ≠ ENCRYPTION
SYMMETRIC = same secret key
ASYMMETRIC = public/private keys
TLS = secure transport
CA = certificate authority
IPsec = security for IP traffic

OFFENSIVE
RECON → ENUMERATION → FIND VULNERABILITY → EXPLOIT → PRIVILEGE ESCALATION → REPORT

DEFENSIVE
COLLECT LOGS → DETECT → INVESTIGATE → CONTAIN → ERADICATE → RECOVER → LEARN
```

---

# 20. Final principle

The goal is not to memorise every definition perfectly.

The goal is to be able to look at a system and reason about it:

```text
What is this?
How does it communicate?
Who can access it?
What permissions does it have?
What is exposed?
What could go wrong?
How could an attacker abuse it?
How could a defender detect it?
How could it be secured?
```

If I can answer those questions, I am no longer just memorising cybersecurity terms — I am starting to think like a security professional.

---

## Sources / verification

The structure and current module list were checked against TryHackMe's current Pre Security path and SEC0 documentation in August 2026.

- TryHackMe Pre Security: https://tryhackme.com/path/outline/presecurity
- TryHackMe SEC0 Certification: https://tryhackme.com/certification/pre-security
- TryHackMe SEC0 Training Content: https://help.tryhackme.com/en/articles/13857378-sec0-training-content

**Note:** TryHackMe can update rooms and paths. If a room changes later, update the relevant section of this file rather than deleting the whole document.

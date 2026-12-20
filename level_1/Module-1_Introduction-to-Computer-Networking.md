# Level 1 --- Networking Fundamentals

## Module 1: Introduction to Computer Networking

> **Goal:** Understand what a computer network is, why we use it, and
> how networks are organized.

## 1. What Is a Computer Network?

A **computer network** is a group of connected devices that communicate
and share data or resources.

**Examples:** - A laptop sends a file to a phone. - Several computers
use one network printer. - A phone connects to a CCTV camera through a
home network.

### What does a network need?

1.  **Devices:** computers, phones, printers, servers, cameras.
2.  **Communication medium:** Ethernet cable, fibre-optic cable, or
    Wi-Fi.
3.  **Protocols:** rules that devices follow to communicate, such as
    TCP/IP.

``` mermaid
flowchart LR
    Laptop --- Router
    Phone --- Router
    Camera --- Router
    Router --- Internet((Internet))
```

## 2. Why Do We Need Networks?

Networks help us to:

  Purpose                  Example
  ------------------------ --------------------------------------------
  Resource sharing         Many users share one printer.
  Data sharing             Send files between devices.
  Communication            Email, messaging, and video calls.
  Internet access          Many devices use one internet connection.
  Centralized management   An admin manages users from a server.
  Remote access            Access office files from another location.

### Advantages and Disadvantages

  Advantages                       Disadvantages
  -------------------------------- -----------------------------------------
  Easy resource and file sharing   Security risks
  Faster communication             Setup and maintenance costs
  Centralized management           Network failure can affect many devices
  Remote access                    Malware can spread across devices

## 3. Types of Networks

Networks are often grouped by the area they cover.

  -----------------------------------------------------------------------
  Type              Full Form         Coverage          Example
  ----------------- ----------------- ----------------- -----------------
  PAN               Personal Area     Around one person Phone connected
                    Network                             to Bluetooth
                                                        earbuds

  LAN               Local Area        Home, office, or  Home or office
                    Network           building          network

  MAN               Metropolitan Area A city or         Networks
                    Network           metropolitan area connecting sites
                                                        across a city

  WAN               Wide Area Network Large geographic  Networks
                                      areas             connecting
                                                        countries; the
                                                        Internet
  -----------------------------------------------------------------------

**Easy way to remember:** PAN = personal, LAN = local, MAN = city, WAN =
wide area.

## 4. Network Architecture

Network architecture describes how devices are organized and how they
communicate.

### 4.1 Client--Server

A **client** requests a service. A **server** provides that service.

**Example:** When you open a website, your browser (client) sends a
request to a web server. The server sends the website data back.

``` mermaid
flowchart TB
    Server[(Server)]
    C1[Client 1] --> Server
    C2[Client 2] --> Server
    C3[Client 3] --> Server
```

**Common examples:** web servers, email servers, file servers, and
database servers.

### 4.2 Peer-to-Peer (P2P)

In a **peer-to-peer network**, devices can share resources directly. A
dedicated central server is not required.

**Example:** Two computers share files directly over a local network.

``` mermaid
flowchart LR
    A[Computer A] --- B[Computer B]
    B --- C[Computer C]
    C --- A
```

### Client--Server vs Peer-to-Peer

  -----------------------------------------------------------------------
  Client--Server                      Peer-to-Peer
  ----------------------------------- -----------------------------------
  Uses a server to provide services   Devices can share directly

  Centralized management              More distributed management

  Common in websites and businesses   Common in small file-sharing
                                      networks
  -----------------------------------------------------------------------

## 5. Network Topologies

A **network topology** is the physical or logical arrangement of devices
and connections in a network.

### 5.1 Bus Topology

All devices connect to one main cable called the **backbone**.

``` mermaid
flowchart LR
    T1((Terminator)) --- B[Backbone cable] --- T2((Terminator))
    PC1[PC 1] --- B
    PC2[PC 2] --- B
    PC3[PC 3] --- B
```

-   **Advantage:** Uses less cable and is simple for small setups.
-   **Disadvantage:** A backbone failure can stop the whole network.

### 5.2 Star Topology

Every device connects to one central device, usually a switch.

``` mermaid
flowchart TB
    SW[Central Switch]
    PC1[PC 1] --- SW
    PC2[PC 2] --- SW
    PC3[PC 3] --- SW
    PC4[PC 4] --- SW
```

-   **Advantage:** Easy to add devices and troubleshoot; one cable
    failure usually affects only one device.
-   **Disadvantage:** If the central switch fails, connected devices
    lose network communication.

### 5.3 Ring Topology

Each device connects to two neighbouring devices, forming a closed loop.

``` mermaid
flowchart LR
    A[PC 1] --- B[PC 2]
    B --- C[PC 3]
    C --- D[PC 4]
    D --- A
```

-   **Advantage:** Data can follow an organized path.
-   **Disadvantage:** In a simple single ring, a broken link can disrupt
    the network.

### 5.4 Mesh Topology

Devices have multiple connections to other devices. In a **full mesh**,
every device connects directly to every other device.

``` mermaid
flowchart TB
    A[Node A] --- B[Node B]
    A --- C[Node C]
    A --- D[Node D]
    B --- C
    B --- D
    C --- D
```

-   **Advantage:** Multiple paths can improve reliability.
-   **Disadvantage:** Requires more connections, ports, and cost.

### 5.5 Tree Topology

Devices are arranged in levels, like branches of a tree.

``` mermaid
flowchart TB
    Core[Core Switch]
    Core --> S1[Department Switch 1]
    Core --> S2[Department Switch 2]
    S1 --> PC1[PC 1]
    S1 --> PC2[PC 2]
    S2 --> PC3[PC 3]
    S2 --> PC4[PC 4]
```

-   **Advantage:** Suitable for expanding and organizing large networks.
-   **Disadvantage:** A failure near the top can affect many connected
    devices.

### 5.6 Hybrid Topology

A hybrid topology combines two or more topology types.

**Example:** Different office departments use star networks, and those
networks connect through a larger backbone.

-   **Advantage:** Flexible and suitable for different network needs.
-   **Disadvantage:** Design and maintenance can be complex and
    expensive.

### Topology Quick Review

  Topology   Main Structure              Main Concern
  ---------- --------------------------- ------------------------
  Bus        One backbone cable          Backbone failure
  Star       One central device          Central device failure
  Ring       Closed loop                 Link failure
  Mesh       Multiple paths              Cost and complexity
  Tree       Hierarchical branches       Upper-level failure
  Hybrid     Combination of topologies   Design complexity

## 6. Key Terms to Remember

-   **Network:** Connected devices that communicate and share resources.
-   **Client:** A device or application that requests a service.
-   **Server:** A device or application that provides a service.
-   **Architecture:** The way a network is organized.
-   **Topology:** The arrangement of network devices and connections.
-   **Backbone:** The main cable or connection that carries network
    traffic in a backbone-based design.
-   **Protocol:** A set of rules for communication between devices.

## 7. Quick Self-Test

Try answering these without looking at the notes:

1.  What is a computer network?
2.  Name three things needed for network communication.
3.  What is the difference between PAN, LAN, MAN, and WAN?
4.  What is the role of a client and a server?
5.  How is peer-to-peer different from client--server?
6.  Which topology uses a central switch?
7.  Which topology uses a backbone cable?
8.  Which topology provides multiple paths between devices?
9.  What is the main weakness of a simple bus topology?
10. What is a hybrid topology?

## 8. Practical Tasks

-   Identify the devices connected to your home router.
-   Draw a simple diagram of your home network.
-   Draw one example each of star, bus, ring, and mesh topology.
-   Explain whether a website normally uses client--server architecture.

------------------------------------------------------------------------

**Module 1 complete:** You should now be able to explain the basic
purpose, types, architecture, and topologies of computer networks.

**Next module:** Basic Networking Components --- Server, Client, NIC,
Hub, Switch, Router, Modem, Access Point, and more.

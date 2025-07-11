# TickNet V1.0
---
## Index

### 1. Introduction
- **1.1 What is Ticknet?** (Short description of the protocol)
- **1.2 Why Ticknet?** (Problems it solves, motivation for its design)
### 2. How Ticknet works?
- **2.1 Relationship to TickLink Technology** (Where Ticknet begins)
- **2.2 Channels and Addressing** (How nodes send and receive messages)
- **2.3 Collision Prevention** (How to avoid collisions)
- **2.4 Reliability and Delivery Model** (What guarantees exist and what can fail)
### 3. Ticknet Protocol Specification
- **3.1 Packet Structure**
    - 3.1.1 Header Format
    - 3.1.2 Payload
- **3.2 Addressing Scheme**
    - 3.2.1 Static Addressing
    - 3.2.2 Dynamic Addressing
- **3.3 Compatibility & Future proofing**
	- 3.3.1 Versioning
	- 3.3.2 Channel addresses
	- 3.3.3 Alternative protocol compatibility
### 4. Ticknet Interfacing
- **4.1 Commands available**
- **4.2 Example usage**
	- 4.2.1 Setup/terminate session
	- 4.2.2 Sending a transmission
	- 4.2.3 Receiving a transmission
### 5. Extensions & Adapters
- **5.1 Word Sizes**
- **5.2 Dynamic addresses**
- **5.3 Extra ports**
- **5.4 Byte stream transmissions**
### 6. Usage Guide
- **6.1 Setting Up a Ticknet Node**
    - 6.1.1 Choosing the right schematic
    - 6.1.2 Getting the Schematic into Minecraft
    - 6.1.3 Address Configuration
- **6.2 Testing if it works**
### 7. Implementation Details
- **7.1 Component Outline**
- **7.2 Item Queue**
- **7.3 Transmitter**
- **7.4 Receiver**
- **7.5 Channel selector**
- **7.6 Priority Queue**
### 8. Future Upgrades and Roadmap
- **8.1 Potential Features for Future Versions**
	- 8.1.1 Direct channels
	- 8.1.2 Dynamic addressing
- **8.2 Community Contributions and Modifications**
### 9. Glossary & References
- **9.1 Glossary of Terms**
- **9.2 References and External Links**

---
## 1. Introduction

### What is Ticknet?
**Ticknet** is a wireless communication protocol for CPUs in Minecraft, designed to provide instant, reliable messaging across an entire dimension without requiring Redstone wiring or chunk loading. Built entirely using vanilla mechanics, Ticknet enables direct communication between nodes without hierarchy, ensuring that any node can send and receive messages efficiently in a cooperative network environment.

### Why Ticknet?
Traditional non-instant Redstone wiring introduces a 2-game tick delay every 18 blocks of distance, making long-range communication slow and impractical for CPU-based systems. Ticknet eliminates this limitation by using [**TickLink**](#ticklink) technology, a mechanism that leverages how Minecraft processes game logic to allow instantaneous communication anywhere in the same dimension. Since it operates entirely within the game’s existing mechanics, it does not require mods, plugins, or external tools.

Ticknet’s flat network topology means that every node operates independently without requiring hierarchical structures, relays, or leader elections. Nodes can communicate directly without intermediaries, ensuring a **fast and scalable** system. Communication supported is unicast and broadcast. Multicast is not directly supported in this version, but potentially in the future it can.

Ticknet follows a **best-effort** delivery model, similar to UDP, where packets are sent to listening nodes without built-in acknowledgments. However, unlike traditional unreliable protocols, it ensures no packet duplication/reordering and **no packet loss** under normal conditions.

This protocol’s design and specifications allows for extensibility, future proofing, as well as the existence of competing standards that will want to use the same base technology and the same channel range.

## 2. How Ticknet Works

### 2.1 TickLink Technology

Ticklink was a technology developed that allowed data to be sent and received from anywhere in the same dimension in minecraft. It has currently some very powerful features, namely:
- Constant delay transmissions
- Wireless medium
- Channel isolation
- Collision prevention
In order to efficiently be integrated with Ticknet more hardware was developed and the last 2 features on the above list were added. All of these properties when combined with the protocols and specifications of Ticknet allow for a system that spans roughly the first 4 layers of the OSI model.

### 2.2 Channels and Addressing

Packets are sent over **channels**. Channels with different address are independent and don't interfere with each other. There is an infinite range of channels that can be used. In fact in the most pure way a channel is only 1 bit, but 8 subchannels that share the same starting bits as the main channel are used to send data in parallel.

All transmissions are done byte by byte, 1 byte every **transmission cycle**. Transmission cycles are a time instant (game tick) in which all transmitters and receivers send/detect the channel's state. These happen continuously with a 1-second interval between cycles.

Each node is identified with a **static address** and that value is used to identify which channel belongs to which node. 
Sending a packet to a specific node is as simple as broadcasting on its assigned channel. 

It is important to mention that channels can be eavesdropped by any other node, but in a cooperative environment as this was designed for, that is not a problem. We also use this same property to allow broadcasting by assigning channel 0 to be the broadcast channel. Multicast is not directly supported but an extension that assigns channels to groups can be implemented in the future at little cost.

### 2.3 Collision Prevention

When multiple nodes transmit at the same time in a channel, nodes who will be receiving that channel will experience what is called a collision. Using TickLink hardware, a collision will cause the resulting byte on the channel to be the equivalent of xoring all bytes from all sources.
They are undesirable because they corrupt transmissions, but there are 2 ways to negate them:
- **Collision Detection:** When a collision is detected, the packet is invalidated and the transmissions are repeated later to ensure no loss of data.
- **Collision Prevention:** If collisions don't happen in the first place, then no data is lost (assuming a cooperative environment)

The best option is to prevent collisions to maximize how much useful time there is for transmissions and that is what Ticknet does. 
Collisions are prevented by having every node agree on who is entitled to transmit at any given time. That is done by making nodes enter a FIFO queue, and a node every cycle checks if its position in the queue (mod 16) is 0. This is a side effect of how the technology is implemented using the game mechanics and means that if 16 or more nodes want to transmit at the same time in the same channel, then multiple people would get assigned permission.
Due to the low likelihood of that event, nothing in the current version is done to avoid it and that is another reason why the protocol is not perfect but **best-effort**. In future the limit of 16 can be raised (at the cost of bigger hardware) to allow for more traffic intense networks.

This system is designed for a cooperative environment as the head could never let go of the priority to transmit stopping others from ever getting access. So after a transmission they stop pinging and if potentially they want to transmit again they go to the end of the queue.

### 2.4 Reliability and Delivery Model

Ticknet operates as a **connectionless** communication protocol, meaning that nodes do not establish persistent connections but instead transmit messages to any listening recipient on a given **channel**. This makes it functionally similar to **UDP**, where messages are sent without requiring acknowledgment or retransmission. However, unlike UDP, Ticknet guarantees that all successfully transmitted messages arrive in order and without duplication. It was mentioned that it was **best-effort** because in some scenarios the messages may be lost:
- **The receiver is not online or actively listening.** If a node is offline or not tuned to the channel at the time of transmission, the message will not be received.
- **The receiver lacks memory to store the message.** Each node has a finite buffer for incoming messages. If this buffer is full, new messages cannot be stored, resulting in data loss.



## 3. Ticknet Protocol Specification
### 3.1 Packet Structure

A packet is a data structure containing information about a message that is being sent on a channel. It contains a header which contains information needed to decode the rest of the packet and the payload which is the useful data that the network is tasked to transmit. 
There are no checksums as it is traditional because no packet interference is expected.
#### 3.1.1 Header
The header contains 3 fields each taking up 1 byte:
- **Magic Number:** A non-zero number that starts the packet so that receivers can know when a transmission is happening. If another protocol that uses the same address range (or even Ticknet on future versions) with a different packet structure can show that by picking a different magic number. If an unknown magic number is detected then the packet is ignored. The value for Ticknet is **69**.
- **Packet Length:** The total length of the packet beyond this point, which includes sender address length and payload length. This value must be be within **\[1, 25\]**. The length right after the magic number is important for nodes to know how long to ignore/capture the data.
- **Sender Address:** The address of the node sending the message.
Destination address is not on the packet because it is implicitly sent on the channel (it is the channel address of where it was sent)
#### 3.1.2 Payload
The bytes immediately after the header are considered payload and there are as much of them as stated in the header minus 1. 
Messages bigger than the maximum allowed must be broken down into multiple packets as Ticknet does not natively support it. The limit for payload in a packet is of 24 bytes. The reason is to give some leeway to application level headers and also be above 16 which is a nice number to segment packets.

### 3.2 Addressing scheme
#### 3.2.1 Static addressing
Current version of Ticknet uses static address to identify a network node. Those addresses are 8-bit wide and there are 254 of them available (range of \[1, 254\]). Address 0 is reserved for broadcast and address 255 is reserved for the event of lack of address space.
Addresses must be unique and constant during the uptime of a node. As such, management of taken/available addresses is important to consider. Ticknet, says nothing regarding this, and it is subject to the individual servers and communities to manage them as they wish.
#### 3.2.2 Dynamic addressing
Dynamic addressing is not directly supported in this version of Ticknet, but there is nothing stopping the use of an adapter that provides a session long unique 8-bit address that the node will use as its "static address".
Look [here](#5-extensions--adapters-1) for more information about Extensions/adapters or [here](#8-future-upgrades-and-roadmap-1) for future plans.

### 3.3 Compatibility & Future proofing
#### 3.3.1 Versioning
Ticknet strives for future and backwards compatibility between minor versions, but in the case of big changes that will restructure packets a new magic number must be used to indicate that the format following it is a different one. This means only Nodes in the same versions will be able to communicate as unsupported version messages will be ignored. 
Magic numbers must be nonzero and number 255 is reserved for the event of lack of numbers. If 255 is used, then the following byte is used to distinguish between protocols/versions. This is not strictly enforced due to the lack of demand and is more of a guideline to follow.
When the time comes, universal commands to ping nodes and ask for information such as versions supported will be implemented, but for now the lack of versions does not justify implementing it.

#### 3.3.2 Channel addresses
 For future proofing, if every address is taken, then address 255 is used and the next byte after that can be used as a new extended address. This is not enforced in the current version.
 
#### 3.3.3 Alternative protocol compatibility
The above restrictions are for protocols that wish to use the same range of channel addresses as Ticknet, but there are alternative ways with less restrictions to not interfere with Ticknet.
Prefixing channel numbers with a magic number would be the desired way as that adds little hardware cost, keeps the same speed and properties, and allows independent network space with zero collisions or shared network cycles.
Alternatively, the offset in network clocks, could also work. Transmission cycles are 1hz and there are 19 other potencial game ticks (20 game tick instants per second total) that Ticknet will not be using the channels for that can be used by other protocols instead. The cost of this approach is also minimal as long as every node follows that. 
Faster protocols that have more frequent cycles for more dense data transmission are also viable as long as they don't share cycles with Ticknet, or have a different magic number.

## 4. Ticknet Interfacing
### 4.1 Commands available
The internal hardware is hidden behind a simple interface that CPUs must use. This means no shared resources are needed and the hardware will contain its own memory/buffers and will manage everything autonomously. 

The interface is made of 4 I/O ports, that upon receiving the signal of read/write will change the internal state of the node. This means that consecutive reads are not guarenteed to read the same data, and depend on the specific port. When the port contains a new output in response to a previous input an acknowledge signal (ack) for the given port is generated. While the ack signal is not given, another operation should not be inputted to the interface.
The input and output parts of the same port are physically separated in the hardware, so write/read as well as acks are separate. Additionally, reading from a port previously just written to will not provide the written value. Some ports will also only contain an output port (the input being physically disconnected) in the case of ports that output readonly attributes. 

Here are all the ports:
- **cmd** (input port): Command input port, takes in a command code and executes it, providing an ack signal when finished. The existing command codes are:
	- `1`: **Setup**, starts to listen and store incoming transmissions.
	- `2`: **Terminate**, stops listenning to incoming transmissions and wipes the memory of previously received transmissions.
	- `4`: **NextPacket**, stops reading current received packet and gets the next one enqueued.
- **cmd** (output port): Command output port outputs a bitmask containing information about the state of the network. 
	- Bit 0 contains whether the interface has packets that have not been read or not. 
	- Bit 1 contains whether the interface is currently on (listenning to incoming transmissions)
- **data** (input port): Data input port takes the written byte and moves it to the packet buffer to later be sent. Excess data sent beyond the limit will not be stored nor sent.
- **data** (output port): Data output port reads the next byte from the payload of the currently read received packet. If a packet is fully read, a **NextPacket** command needs to be issued for meaningful data to be read, otherwise this operation will return 0s.
- **send** (input port): Sender input port flushes the packet buffer and schedules a transmission of the stored data to the specified channel written to this port. If sender address is 0 then this will broadcast the packet to every active node. Header is included in the packet by default.
- **send** (output port): Sender output port reads the address of the sender of the currently read packet. If this value is 0 then no valid packet is being read.
- **size** (output port): Size output port returns how many bytes are left in the currently read packet.

### 4.2 Example usage <a id='4_2'></a>
There is no human code for interacting with the interface, but the following examples are written in the URCL assembly language, providing a low level view of how CPUs might interact with the network interface to perform some basic operations.
We will assume the names of the ports will have the `TN_` prefix for identification, so the Command port will be named `TN_cmd`.
Additionally to make it easier, we will directly use macros to map command names to their command codes:
```
// Mapping commands to their command codes
@DEFINE SETUP 1
@DEFINE TERMINATE 2
@DEFINE NEXT_PACKET 4

// Eg: Using @SETUP will replace it with 1
```

#### 4.2.1 Setup/terminate session
Here is how you can setup your node to listen:
```
OUT %TN_cmd @SETUP
// interface is now online and listenning to incoming transmissions

//After some time we turn it off
OUT %TN_cmd @TERMINATE
```
#### 4.2.2 Sending a transmission
Broadcasting "Hello" to all members of the network:
```
OUT %TN_cmd @SETUP
// interface is now online and listenning to incoming transmissions

OUT %TN_cmd @SETUP     // interface is now online and listenning to incoming transmissions

OUT %TN_data 'H'       // sending 'H' to the transmission buffer
OUT %TN_data 'e'       // sending 'e' to the transmission buffer
OUT %TN_data 'l'       // ...
OUT %TN_data 'l'
OUT %TN_data 'o'

OUT %TN_send 0         // sending it to global channel (broadcast)

//After some time we turn it off
OUT %TN_cmd @TERMINATE
```
#### 4.2.3 Receiving a transmission
Any transmission (sent directly or broadcasted) is received in the same way with no distinction. This program will save the sender of the transmission and print the message character by character in a loop.
```
OUT %TN_cmd @SETUP
// interface is now online and listenning to incoming transmissions

.busy_waiting
	OUT %TN_cmd @NEXT_PACKET  // try to get the next packet
	IN R1 %TN_send            // packet sender in R2
BZR .busy_waiting R1          // if sender == 0 try again

IN R1 %TN_size                // length in R1

.loop
	IN R2 %TN_data            // fetch the byte
	OUT %text R2              // print character
	DEC R1 R1                 // decrement the length of remaining message
BRP .loop R1                  // if length > 0 go back

//After some time we turn it off
OUT %TN_cmd @TERMINATE
```


---

## 5. Extensions & Adapters

Unlike real world communication technologies where the speed of computers far outmatches communication speed, in minecraft they are in the same level. This means that less load on the cpu side when controlling the interface or when simulating higher level concepts will help in terms of overall speed of the communication. 
Because trying to cover all cases in a single piece of hardware would lead to a lot of complexity that would be very often unneeded, we Ticknet proposes an Adapter/Extension model.
If a certain functionality is needed then the best approach is to include additional hardware at the head of the interface to allow for said functionality without having to burden the cpu with it.

### 5.1 Word Sizes
Ticknet works by sending a byte per cycle in the network, and the interface is expecting byte by byte interaction on both its I/O ports, but despite byte unit being a standard, cpus that do not have 8-bit words might face some issues.
For example communication between cpus whose word size is more than 8 bits will need to serialize their words into multiple bytes and reconstruct them. This would traditionally cost extra cpu cycles doing bitwise operations. Cpus that have a word smaller than 8 bits would only be able to use a section of the bits and transmissions would be inefficient.

In the proposed model, the solution is attaching an adapter that will have an identical interface to the original Ticknet interface and dispatch the original CPU operations into multiple interface operations, while hiding that work from the CPU.
More specifically, a 16-bit cpu could send a 16-bit word to send across the network, and the adapter would split that word into 2 bytes and put them sequentially on a packet, and at the receiving end, it would merge the bytes.
A 4-bit cpu would send multiple nibbles, and every pair would be grouped into a byte (with padding if necessary), transmitted and split at the end.

### 5.2 Dynamic Addresses
Node addresses are 8-bit and must be unique for any two online nodes. That is all that is needed for the network to function. This means that there is the possibility of the same node having different addresses in different network sessions or even change it address in the middle of a session. Whether or not this might other confuse nodes, it is another matter of debate.

As mentioned in a previous section, it is possible then to have a dynamic addressed network, even if the underlaying Ticknet network is not aware of that. As such, an Extension for dynamic addressing can be implemented and included in the nodes as long as the properties mentioned are satisfied. So even if it is not part of the current version of Ticknet, one can use this extension to have dynamic addressing.

A very useful complement to this extension is a DNS that maps names into dynamic addresses, solving the problem of getting the addresses. 
This version of the specification does not provide any standard as to how this is achieved, but a possible solution is a simple discovery based protocol where nodes periodically broadcast their dynamic address on the global channel and interested nodes save that information. 
Another more feasible information is by broadcasting a query for the dynamic address of a name and the node responding directly to the request. Both options are on the user side to implement if they wish to do so.

### 5.3 Less Ports
<!--As it can be seen in the [code examples](42-example-usage-), every operation does not explicitly wait for feedback of when it is done, nor does it check for errors before proceeding.  This is a design decision, we decided that internal errors were so rare, that the only real way of errors being generated would be by missusing the interface, because some restrictions were not met or because it did not wait the required time marked by the ack.

The reason was that returning a status code after each operation when repeated many times these can slow down and add a lot of undesired instructions on the controller side.
For example: if an error occurred you might want to try again, this sort of behavior done on the cpu side must be done with loops which mean branches and for such a simple task it becomes complex pretty soon.

If a program can guarantee that no error will be generated, then error checking can be skipped entirely. For common operations such as inputting another byte in the `data` port, it only fails when trying to exceed the limits on packet length, but on sending, making sure the data being send does not exceed the limit and on receiving, using the length field to control how many bytes are left to read ensures perfect use.

Correct usage is not something the interface can control, but having to issue an operation to indicate the interface to update the port could be avoided if a single read/write to the data port would generate the appropriate `getByte` or `putByte` commands. 
The same could be thought about other commands. If there is no shortage of I/O ports then each can be associated with a command as reduce the code complexity.
When combined with perfect usage, it reduces length of programs as can be seen in the examples below.-->

As it can be seen in the [interface](41-commands-available-), there are 4 I/O ports that are used to operate the node. If this is a limitation in the sense that the CPU operating the interface does not have the available ports then the interface can be reduced to 2 ports:
- `lports_cmd`: this port will be responsible to input what command is needed to be execute, or in its output variant this may output the result of said operation (error/success code).
- `lports_data`: this port will contain the data argument needed to execute other commands, or output the result of commands.

We can see how this scheme can be used by reriting the same examples in [code examples](42-example-usage-).

```
// Mapping commands to their command codes
@DEFINE SETUP 0
@DEFINE TERMINATE 1 
@DEFINE PUT_BYTE 2     // equivalent to writing to data port
@DEFINE SEND 3         // equivalent to writing to send port
@DEFINE GET_BYTE 4     // equivalent to reading from data port
@DEFINE NEXT_PACKET 5
@DEFINE GET_SIZE 6     // equivalent to reading from size port
@DEFINE GET_SENDER 7   // equivalent to reading from send port

// Eg: Using @SETUP will replace it with 0
```

#### 5.3.1 Sending a transmission (revised)
```
OUT %TN_lports_cmd @SETUP
// interface is now online and listenning to incoming transmissions

OUT %TN_lports_data 'H'       // putting 'H' as argument to command
OUT %TN_lports_cmd @PUT_BYTE  // putting what was stored ('H') in buffer
OUT %TN_lports_data 'e'
OUT %TN_lports_cmd @PUT_BYTE
OUT %TN_lports_data 'l'
OUT %TN_lports_cmd @PUT_BYTE
// OUT %TN_lports_data 'l'
// we did not need to set the port to 'l' twice because that value was already there
OUT %TN_lports_cmd @PUT_BYTE  
OUT %TN_lports_data 'o'
OUT %TN_lports_cmd @PUT_BYTE

OUT %TN_lports_data 0         // sender is 0
OUT %TN_lports_cmd @SEND

//After some time we turn it off
OUT %TN_lports_cmd @TERMINATE
```

#### 5.3.2 Receiving a transmission (revised)
```
OUT %TN_lports_cmd @SETUP
// interface is now online and listenning to incoming transmissions

.busy_waiting
	OUT %TN_lports_cmd @NEXT_PACKET  // try to get the next packet
	IN R1 %TN_lports_cmd             // save result of operation in R1
BNZ .busy_waiting R1                 // if error code != 0 try again

OUT %TN_lports_cmd @GET_SIZE
IN R1 %TN_lports_data     // length in R1
OUT %TN_lports_cmd @GET_SENDER
IN R2 %TN_lports_data     // sender in R2

.loop
	OUT %TN_lports_cmd @GET_BYTE
	IN R2 %TN_lports_data // fetch the byte
	OUT %text R2          // print character
	DEC R1 R1             // decrement the length of remaining message
BRP .loop R1              // if length > 0 go back

//After some time we turn it off
OUT %TN_lports_cmd @TERMINATE
```

### 5.4 Byte stream transmissions

Ticknet by default behaves a lot like UDP being message oriented instead of a connection oriented protocol. In some applications it is useful to have a byte stream flowing, and by default Ticknet does not support it. 
Just like the previous cases, an adapter is the solution presented. It groups sections of the byte stream in the same packet and sends them whenever they get full. To make sure no unsent bytes get trapped indefinitely waiting for more data to fill the buffer, it is possible to flush the buffers on demand.
On the receiving end, bytes are read in sequence just like normal, but on the end of a packet, it will automatically get the next one (if available) to provide a continuous stream of data.

The controls of the adapter are identical to those of the original interface. While sending it will automatically insert some send operations when the buffer is full, and while receiving it will skip packets until a new one from the same sender is found and reads continuously.
This adaptor does not handle well multiple stream from multiple nodes at the same time , and it is up to the user to configure the destination address on the `send` port for which node the connection is currently established with.

## 6. Usage Guide
### 6.1 Setting Up a Ticknet Node

Before thinking about pasting the Ticknet nodes and starting communications, it is important to consider what kind of network is desired. The different properties and necessities will likely influence which version and even which adapters/extensions are going to be recommended.
Another important factor is the possible existence of another competing wireless communication protocol that might conflict your server. If none exist then follow the instructions below.
#### 6.1.1 Choosing the right schematic


The names of the schematics follow a pattern to be easily identified: `TN_v<version>_<addressing>_<bits>_<extras>.schem`
- `version` represents which version of the protocol it is using
- `addressing` tells what kind of addressing mode it is using. It can be:
	- `static`->  the default
	- `dynamic` -> using the dynamic addressing extension (explained in [this section](#52-dynamic-addresses))
- `bits` tells you how many bits the I/O ports are. Currently there is support for: `4b`, `8b`, `16b`
- `extras` are for any other adapters to the interface. There can be multiple ones combined:
	- `stream` it makes the network interface work with streams instead of packets (more information [here](#54-byte-stream-transmissions))
	- `lports` it uses the version that has less ports for each common command (more information [here](#53-less-ports)).

The simples (and most efficient) version is the default: `TN_v1.0.1_static_8b.schem`

When 4 I/O ports are not available using `lports` will reduce that number to 2 ports to allow for control at a little less efficiency: `TN_v1.0.1_static_8b_lports.schem`

For big servers where there will be hundreds of unique Ticknet devices (> 250) addresses would run out, so dynamic addressing can be used: `TN_v1.0.1_dynamic_8b.schem`

If you are still unsure of which you should choose, come talk to us on Ticknet [discord](https://discord.gg/fxMHSXdhYS).

<!--After choosing the schematic, head over to `schematics/release` folder of this repository, download the chosen schematic file, drag it into the schematics folder of your server or get access to it however your server does it, and paste it (`/paste`) in a clear space so you know what it looks like, and so you can later avoid breaking the nearby builds.
In order to have it paste correctly you need to run the command: `/perf off`. This will ensure the initial state of the build is preserved and blocks wont update on pasting.-->

After choosing the schematic, you just need to get it physically on your minecraft world. Read carefully the next information so you can follow all the steps correctly and have it pasted without any issues.

#### 6.1.2 Getting the Schematic into Minecraft

**WARNING:** the current versions are not rotation invariant, so **do NOT rotate** the schematic with world edit before pasting as that will break it. We are actively working on removing this limitation.

The node needs direct sky light access in some locations so be sure to not cover that with any solid block. The time of day is irrelevant for the build and it will work regardless.
A good practice is to paste the schematic in an empty area (or delete any previously existing redstone) and avoid moving it with the `move` command. It is recommended you paste again in the desired location.

The wireless technology is perfectly vanilla compatible, however some problems might arise in singleplayer, and as such it is recommended that a local server is used or [this mod]([https://github.com/MESLewis/local-server-entity-id-fix/](https://github.com/MESLewis/local-server-entity-id-fix/ "https://github.com/MESLewis/local-server-entity-id-fix/")) applied.
The safest bet is just a redstone server that has entities enabled as dropping shulkers and items are a requirement.

Here is the step by step process:
1. Browse the `schematics/release` folder for the available nodes (for a simple default pick `TN_v1.0.1_static_8b.schem`)
2. Download the selected `.schem` file.
3. Put the file into the schems folder of worldedit (if folder does not exist, create like shown)
	- In Bukkit/Spigot servers: `.minecraft/config/worldedit/schematics`
	- In Forge/Fabric/SinglePlayer: `.minecraft/plugins/WorldEdit/schematics`
	- Use your server's schematic manager if the files are not accessible directly or ask the staff for assistance.
4. Run the following minecraft commands on the console in order:
	1. `//perf off`
	2. `//schem load <schem>` where `<schem>` is the schematic file name.
	3. `//paste -a`
5. Input a unique static address (if your schematic uses static addressing)

#### 6.1.3 Address Configuration
If you chose static address your build will come with the default value of 0 for your address. This is an invalid address and you will need to change it to a suitable value in order to operate it. You can find that setting in the side of the build where it leads to a red concrete wire.
There should never be two nodes with the same address online at the same time, so check with your server's management, or simply ask online players which addresses are currently taken.
### 6.2 Testing if it works
In order to know if it works, you can run some operations manually with two identical instances of your schematic. Test some of the [code examples](42-example-usage-) by inputting the ports manually and checking for the desired behaviour. If anything goes wrong and you are confident you followed the instructions carefully, you can ask for help directly in our [discord](https://discord.gg/fxMHSXdhYS) server.

## 7. Implementation Details
TODO explain what each parts does and post pictures of it (when it is done)

## 8. Future Upgrades and Roadmap
### 8.1 Potential Features for Future Versions
The current specification is subject to changes and improvements.
The next plans for Ticknet involve adding security mechanisms that ensure availability, confidentiality, and integrity of data sent. These will most likely be done using direct channels.
#### 8.1.1 Direct Channels
Direct channels are similar to normal channels except they are secret (non detectable by any means) to anyone outside the chosen group, and ensure perfect future/backward secrecy. This is true because all parties that willl belong to the group, will be at the same tick, be using the same redstone component priority and as such will be in the same channel. Additionally all future cycles will be tied to that priority in that same game tick, which means that even knowing which priority was used, one cannot join because that moment has passed, ensuring no messages on that channel will be eavesdropped. 

This method relies on the fact that a channel can be created with no attacker. It is not possible to detect who is in that group channel. Channel creation is still in consideration to ensure safe and reliable group creation. This will also be most likely the best way to do multicast and avoid the need for a separate built-in implementation on normal channels.

#### 8.1.2 Dynamic addressing

As mentioned in a [previous section](#52-dynamic-addresses), static address has the issue that 2 network addresses cannot be equal at the same time. A true plug and play node should not have to check all addresses online (and possibly not online that might turn on), but rather take a free address and adjust automatically.
With this goal in mind future versions of TickNet will address this issue for good.

### 8.2 Community Contributions and Modifications
Ticknet started as a small project, with very few people working on it, but while adoption becomes widespread, we expect interested people to want to contribute to it. That can be done by done by improving the specifications/standards and/or developing the needed hardware for them. 

Alternatively, certain extensions and adapters for specific purposes can be done to lower the barrier or improve efficiency when interacting with it. These dont require a lot of knowledge about the underlaying technology, just how the interface is setup, so its a perfect entry point for those that wish to start somewhere.

If you wish to contribute, join our [discord](https://discord.gg/fxMHSXdhYS) server and ask.

## 9. Glossary & References

### 9.1 Glossary of Terms

- NIF (network interface) -> Collection of systems that represent a Node in the Network. Each NIF has a unique identifier (its address). By interfacing with the NIF one can send data and receive data from other nodes
- Packet -> The raw bytes that are sent between NIFs. They have the following format: Magic number + Length + Sender Address + Payload Data
- Channel -> Means through which communication between nodes is done. There are infinite channels that work independently in parallel. Each channel can be identified with a positive integer (channel ID).
- Public Channel -> A channel that every node can read or write data to. Public Channels work as inboxes for nodes. The owner of a channel is the node whose address matches the channel ID. There are 256 public channels.
- Global Channel -> The public channel that has no owner (ID = 0). Every transmission made here is a broadcast that will should be received by every node.
- Transmission Cycle ->  Synchronized interval at which data can be sent to a channel. 1 byte of data is sent alongside the ping bit.
- Ping bit -> Bit sent alongside the useful data that is always set to 1 when a transmission is happening. This should warn receivers that the channel is busy with a transmission in the current cycle
- TickLink -> Set of Minecraft technologies that allow information to be sent wireless from a transmitter to a receiver.
- Transciever -> Hardware that allows for transmitting and receiving data simultaneously.

### 9.2 References and External Links

[TickNet Discord](https://discord.gg/fxMHSXdhYS): This is where we post development updates, engage in discussion, recreation and ask for help when something is wrong. Feel free to join and say hi!

[URCL Discord](https://discord.gg/Nv8jzWg5j8): This is the best place to learn about URCL asm language that was used for our code examples. If you are interested in learning about that, then ask there.

[Worldedit](https://www.curseforge.com/minecraft/mc-mods/worldedit): A server side mod for loading and pasting schematics into your minecraft world. Essential to using TickNet.

[IETF rfc2119](https://datatracker.ietf.org/doc/html/rfc2119 "https://datatracker.ietf.org/doc/html/rfc2119"): The standard from which the meaning that common words in specification documents (such as "Must" and "Should") are meant to be interpreted as.

#Overview

The purpose of this system is to implement an onion router for HTTP requests. The system will consist of the following components: client, router, and lookup server.

High level system overview:

![](http://images.vice.com/motherboard/content-images/contentimage/17007/1416358511219947.png)

#Client
A command line application for sending HTTP requests to the onion router network. The algorithm used by the client for each request is as follows:

1. Generate a path through the network using information gathered from the lookup server. The path must contain at least three unique nodes in the network to ensure that no node knows the complete path.
2. Encrypt the message using the the public key of each node in the network (all provided by the lookup server).
3. Create a connection to the first node in the path, if non exists, and send the encrypted message.

##Message encryption
Message encryption in onion routing is based on public key cryptography. The client receives each router's public key when requesting router locations from the lookup server. Assuming that the client chooses the path A-B-C in the network, the message will be encrypted with each node's public key in the reverse order of the path. The resulting encrypted data is called the 'onion' and each router in the path will 'peel' a layer off, using their private key, so the final node can send the message.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Onion_diagram.svg/875px-Onion_diagram.svg.png)

#Router
The Router's main responsibilities are as follows: 
+ making their presence know by registering with the lookup server
+ Creating connection with other members of the network
+ routing message

##Key pairs
The onion router makes use of three different public-private key pairs:
+ Identity: used to prove identity to the lookup service
+ Onion: used for message encryption, public key is given to the lookup service
+ Connection: used for securing connections between nodes in the network

##Connection Creation


#Lookup Server
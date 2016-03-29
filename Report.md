#The Problem
In the recent years internet privacy has become a much bigger issue, causing anonymity systems such as VPN and TOR to become more popular. While anonymity systems don't provide perfect protection of your data, which is why HTTPS is recommended, they provide at least one layer of anonymity between you and the destination. This layer of anonymity means that the destination server doesn't know know who the source is, but the intermediate server does, which is why the best anonymity systems are large networks of servers. A large network means many layers of anonymity and each server should have a hard time distinguishing between a source and intermediate participant in the network.

#Related Work
Years of research and implementation has been done in the area of anonymity networks, you can find the documents I consulted while designing my system in the references. The most well known network today is TOR (The Onion Router), it was originally researched and developed by branches of the US government for protecting their communication over the internet. TOR doesn't make any guarantee of perfect anonymity, but it is more than enough for the average user who isn't hyper paranoid. The general idea of onion routing, used by TOR, is a design that is based on using multiple proxy servers for each request; however, services known as VPN provide a single layer of anonymity, basically a hosted proxy service, which is perfect for the every day user.

#Design
##Overview

The purpose of this system is to implement an onion router for HTTP requests. The system will consist of the following components: 
+ client
+ router
+ lookup server.

system diagram:

![](http://images.vice.com/motherboard/content-images/contentimage/17007/1416358511219947.png)

##Client
A command line application for sending HTTP requests to the onion router network. The algorithm used by the client for each request is as follows:

1. Generate a path through the network using information gathered from the lookup server. The path must contain at least three unique nodes in the network to ensure that no node knows the complete path.
2. Encrypt the message using the the public key of each node in the network (all provided by the lookup server).
3. Create a connection to the first node in the path, if non exists, and send the encrypted message.

The client has a single public-private key pair that is used for TLS connections to nodes in the network.

###Message encryption
Message encryption in onion routing is based on public key cryptography. The client receives each router's public key when requesting router locations from the lookup server. Assuming that the client chooses the path A-B-C in the network, the message will be encrypted with each node's public key in the reverse order of the path. The resulting encrypted data is called the 'onion' and each router in the path will 'peel' a layer off, using their private key, so the final node can send the message.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Onion_diagram.svg/875px-Onion_diagram.svg.png)

##Router
The Router's main responsibilities are as follows: 
+ Making their presence know by registering with the lookup server
+ Creating connection with other members of the network
+ Routing message

The router is responsible for registering with the lookup server at startup and periodically after that. If no interaction with the lookup server is made after the initial registration the node will be seen as being down and removed from the lookup server's data.

###Key pairs
The onion router makes use of three different public-private key pairs:
+ Identity: used to prove identity to the lookup service
+ Onion: used for message encryption, public key is given to the lookup service
+ Connection: used for securing connections between nodes in the network

###Connection Setup
Connection setup begins with creating a TLS protected TCP connection between the machines; however, if a connection already exists then multiplexing can be done over the existing connection. Assuming node A is connection to B, A sends a create message to B and B will create a session and return the session ID to A. Sessions are used to allow connection multiplexing for multiple requests so requests can use the same path through the network, improving efficiency. Each router internally has a session store that associates incoming and outgoing connection, as well as the sessions associated to those connections.

###Message Routing
Message routing begins after a connection and session has been setup, now data can be moved between nodes. There as two cases for routing depending on where the message is received from. Messages from an inbound connection (from the client) are decrypted using the node's onion private key. Once decrypted the message will have the location of the next hop in the network, the router will pass the message to the next node, possibly creating a connection in the process; however, if after decrypting the message is for the destination server then the node will perform the HTTP request. Messages from an outbound connection (response to the client) are encrypted/signed with the onion private key; however, encryption with the private key can be decrypted by anyone so a hash may be taken of the data for data validation by the client. Once encrypted the message is passed along to the inbound connection associated to the current session. When the data gets to the client the data is decrypted using the onion public key for all nodes in the path, then data validation is performed.

###Fault Tolerance
Fault tolerance for network and node failure will be implemented. When a connection between nodes is broken a reconnect will be attempted, but if unsuccessful the node will be seen as down and a tear down will begin. Tear down is a way of gracefully destroying all sessions and connections associated directly, or indirectly, with the failed node/link. Control message will be propagated through the network, resulting in the client eventually being notified of broken paths and possibly failed requests. Less extreme failure like failure to send a message between nodes or connection creation failure can also be handled in a similar manner.

##Lookup Server
The Purpose of the lookup server is to provide information about the network to clients so they can create paths for their messages. Two access interfaces will be implemented, HTTPS for information requests and secure TCP for routers to register their presence. The server will feature a presence setup where routers that don't make their presence known within a time frame will be removed from the list of active nodes.

The lookup server uses one public-private key pair for TLS connections to routers and one certificate for the HTTPS interface.

###Presence Registration
The high level overview is as follows:

1. Create a secure TLS TCP connection
2. Send server information consisting of network location and public keys
3. Prove identity
4. Acknowledge failure/completion and destroy connection 

###Data Sent
The data sent to the lookup server consists of the server's
+ ip/url
+ port
+ Identification public key
+ Onion public key

Every identification public key, ip/port pair, and onion public key known to the server must be unique, so every server can only have one router. The full list of data above only needs to be sent when the server doesn't already have it, usually on initial registration or after an down time. During periodic registration the only required data is the identification public key.

###Proving Identity
To protect the integrity of the data stored in the server data received from a router isn't blindly trusted. If identity wasn't checked anyone could poison the server by changing a server's location, or replace a public key will junk; therefore, certain validation measures must be taken to protect the data. Once a connection is created the router will send data over the connection, then a signature challenge will be performed. A signature challenge is where the server chooses a large random number and sends it to the router, the router then signs the number with it's private key (basically encrypt with private key) and the signed number is sent back to the server. Once the server receives the signed number it will verify the signature by decrypting using the router's public key and verifying the number is unchanged. The purpose of this challenge is to prove that the router owns the private key associated with the pubic key, thus proving the router's identity.

##Design Justification
My design features the core encryption and anonymity features of an onion router. While a large onion router like TOR is very complicated and rich with the security features needed on the open web, my design lacks many of those details due to time allowed and my cryptography knowledge. The client, for simplicity, only supports HTTP requests and is command line based, removing the development time needed to create a GUI application. The router still supports message encryption and encryption between nodes, however, there is only one node type instead of having a distinction between entry/exit nodes and regular nodes. Only having one node type brings in the problem of exit nodes seeing plain text messages. The lookup server is the biggest point of failure in the network, since without them the client knows nothing. My justification for a centralized lookup server is that another solution would introduce many complexities that would be hard to handle in the given time. Moving the lookup server from a central location to part of the network has been done by TOR after attacks (with the goal of taking down the network) on their central services. Although the lookup server does have a number of security features that protect it from malicious requests and impersonation.

#Implementation
The system was implemented completely in Java without the use of external libraries. The implementation does vary slightly from the original design, I will discuss all the major differences in the design analysis section. It is easily deployable, requiring minimal configuration using a properties file and the creation of RSA keys. The Maven build system was used for the four projects that make up the system, lookup, client, router, and shared.

#Evaluation
##System performance test
###Setup and Process
A single lookup server and six routers, all running on my laptop, compose the system that the requests were run against. I created a script that runs many requests on the system, all directed at the url "http://www.google.com", and with a path length of three. The script outputs data about the completed requests latency.

###Results

| # of requests | # successful  | min latency | max latency | median latency | average latency |
| ------------- | ------------- | ----------- | ----------- | -------------- | --------------- |
| 5             | 5             | 5428ms      | 6013ms      | 5501ms         | 5686ms          |
| 10            | 10            | 9427ms      | 1130ms      | 10279ms        | 10269ms         |
| 50            | 50            | 32516ms     | 49688ms     | 42395ms        | 41596ms         |
| 100           | 99            | 39558ms     | 99183ms     | 80226ms        | 77033ms         |
| 200           | 164           | 34720ms     | 163488ms    | 127091ms       | 119918ms        |

###Observations
Due to the test being run on my laptop the processing power of each router was lower than if they were each run on a separate machine; however, network latency and failure would be more of a factor. The The main results from this test are how slow the encryption is and the system starts breaking at around 100 simultaneous requests. The encryption would be much faster if the payload wasn't so large, the entire google.com webpage. As for the requests being lost, it may have something to do with broken links and failure to reconnect, but more investigation would be required.

##Design analysis

###Comparison to Original Design
The features circuit tear down and connection encryption didn't make it into the final implementation. Circuit tear down didn't make it because of time and it seemed to be an addition instead of necessity. The connection encryption didn't make it because I had issues implementing it and it isn't needed for a basic system like this. Another area where implementation differs is the concept of setting up the path through the network (including creating connection and sessions) before sending the data. In the design, the connection and session were created in a lazy manner, but in the implementation a more active approach is used. Due to the changes to path creation, the packet structure also changed, in the design the packets are nested, but the packets no longer need to know the next ip/port, so the next session id can be used. in the implementation the packet consists of a command, sessionID, and payload, the sessionID is altered during routing with the ID associated with the next node, and payload is encrypted/decrypted during routing. 

###Design Pros
The mesh nature of the system, with the exception of the lookup server, means that it can scale to a large number of nodes with ease, and given more development work, can handle failure. The routers are very simple and only handle making their presence known to the server, storing the routing/session data, and processing packets. making the router easily extensible for new protocol features and implementing fault tolerance features. The part of the design of onion routers that works for anonymity networks is the need-to-know basis that the routers have. The router only only knows the previous and next step for each path in the network, resulting in the client being much more complex than the router. the client manages all parts of the request process by making many asynchronous requests into the network.

###Design Cons/Future Work
The main issue with my design is the lookup server being a single point of failure for the entire network, since, without it the client is rendered useless. Two possible changes that remove this issue are redundant servers and making routers manage network state. redundant servers is definitely the easier design, with the only issue being consistency between servers. multiple lookup servers would mean that routers would need to register with multiple servers, but if the number of lookup servers get very large or the servers frequently move, the routers may need frequent reconfiguring. The option of moving the network state management to the routers is significantly more complex because of consistency issues and network bootstrapping. Consistency can be solved by implementing a protocol for propagating changes though the network, an eventual consistency solution. Network bootstrapping for the client and routers is a bigger issue because of the anonymity implications, one solution is to have major nodes in the network that act as the bootstrap nodes. The anonymity implication of the in-network approach is the client's request for network data being used as a way of identifying clients. Initial contact between the client and the network could be done by the trusted bootstrap nodes and later network state requests could be done through the network for anonymity.

#References
http://www.onion-router.net/Publications/CACM-1999.pdf

http://ntrg.cs.tcd.ie/undergrad/4ba2.05/group10/

https://gitweb.torproject.org/torspec.git/tree/tor-spec.txt

https://svn.torproject.org/svn/projects/design-paper/tor-design.html

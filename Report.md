#The Problem
In the recent years internet privacy has become a much bigger issue, causing anonymity systems such as VPN and TOR to become more popular. While anonymity systems don't provide perfect protection of your data, which is why HTTPS is recommended, they provide at least one layer of anonymity between you and the destination. This layer of anonymity means that the destination server doesn't know know who you are, but the intermediate server does, which is why the best anonymity systems are large networks of servers. A large network means many layers of anonymity and each server should have a hard time distinguishing between a source and intermediate participant in the network.

#Related Work
Years of research and implementation has been done in the area of anonymity networks, you can find the documents I consulted while designing my system in the references. The most well known network today is TOR (The Onion Router), it was originally researched and developed by branches of the US government for protecting their communication over the internet. TOR doesn't make any guarantee of perfect anonymity, but it is more than enough for the average user who isn't hyper paranoid. The general idea of onion routing, used by TOR, is a design that is based on using multiple proxy servers for each request; however, services known as VPN provide a single layer of anonymity, basically a hosted proxy service, which is perfect for the every day user.

#Design
The original design document can be found here: [https://github.com/tritenour01/Onion-Router/wiki/Design-Doc](https://github.com/tritenour01/Onion-Router/wiki/Design-Doc)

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

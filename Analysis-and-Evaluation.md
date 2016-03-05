# System performance test

##Setup and Process
A single lookup server and six routers, all running on my laptop, compose the system that the requests were run against. I chose to run the system on my laptop to save time and because I wasn't interested in the effects of latency on the system. I created a script that creates many requests for the system, all directed at the url "http://www.google.com", and with a path length of three. The script outputs data about the completed requests' latency.

## Raw Results

| # of requests | # successful  | min latency | max latency | median latency | average latency |
| ------------- | ------------- | ----------- | ----------- | -------------- | --------------- |
| 5             | 5             | 5428ms      | 6013ms      | 5501ms         | 5686ms          |
| 10            | 10            | 9427ms      | 1130ms      | 10279ms        | 10269ms         |
| 50            | 50            | 32516ms     | 49688ms     | 42395ms        | 41596ms         |
| 100           | 99            | 39558ms     | 99183ms     | 80226ms        | 77033ms         |
| 200           | 164           | 34720ms     | 163488ms    | 127091ms       | 119918ms        |

##Observations
Due to the test being run on my laptop the processing power of each router was loser than if they were each run on a separate machine; however, network latency and failure would also be a factor. The The main results from this test are how slow the encryption is and the system starts breaking at around 100 simultaneous requests. The encryption would be much faster if the payload wasn't so large, the entire google.com webpage. As for the requests being lost, it may have something to do with broken links and failure to reconnect, but more investigation would be required.

#Design analysis

##Comparison to Original Design
The features circuit tear down and connection encryption didn't make it into the final implementation. Circuit tear down didn't make it because of time and it seemed to be an addition instead of necessity. The connection encryption didn't make it because I had issues implementing it and it isn't needed for a basic system like this. Another area there implementation is the concept of setting up the path through the network (including creating connection and sessions) before sending the data. In the design, the connection and session were created in a lazy manner, but in the implementation a more active approach is used. Due to the changes to path creation, the packet structure also changed, in the design the packets are nested, but the packets no longer need to know the next ip/port, so the next session id can be used. in the implementation the packet consists of a command, sessionID, and payload, the sessionID is altered during routing with the ID associated with the next node, and payload is encrypted/encrypted during routing. 

##Design Pros
The mesh nature of the system, with the exception of the lookup server, means that it can scale to a large number of nodes with ease, and given more development work, can handle failure. The routers are very simple and only handle making their presence known to the server, storing the routing/session data, and processing packets. making the router easily extensible for new protocol features and implementing fault tolerance features. The part of the design of onion routers that works for anonymity networks is the need-to-know basis that the routers have. The router only only knows the previous and next step for each path in the network, resulting in the client being much more complex than the router. the client manages all parts of the request process by making many asynchronous requests into the network.

##Design Cons and Possible Improvements
The main issue with my design is the lookup server being a single point of failure for the entire network, since, without it the client is rendered useless. Two possible changes that remove this issue are redundant servers and making routers manage network state. redundant servers is definitely the easier design, with the only issue being consistency between servers. multiple lookup servers would mean that routers would need to register with multiple servers, but is the number of lookup servers get very large or the servers frequently more, the routers may need frequent reconfiguring. The option of moving the network state management to the routers is significantly more complex because of consistency issues and network bootstrapping. Consistency can be solved by implementing a protocol for propagating changes though the network, an eventual consistency solution. Network bootstrapping for the client and routers is a bigger issue because of the anonymity implications, one solution is to have major nodes in the network that act as the bootstrap nodes. The anonymity implication of the in-network approach is the client's request for network data being used as a way of identifying clients. Initial contact between the client and the network could be done by the trusted bootstrap nodes and later network state requests could be done through the network for anonymity.
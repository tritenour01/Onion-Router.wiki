#The Problem
In the recent years internet privacy has become a much bigger issue, causing anonymity systems such as VPN and TOR to become more popular. While anonymity systems don't provide perfect protection of your data, which is why HTTPS is recommended, they provide at least one layer of anonymity between you and the destination. This layer of anonymity means that the destination server doesn't know know who you are, but the intermediate server does, which is why the best anonymity systems are large networks of servers. A large network means many layers of anonymity and each server should have a hard time distinguishing between a source and intermediate participant in the network.

#Related Work
Years of research and implementation has been done in the area of anonymity networks, you can find the documents I consulted while designing my system in the references. The most well known network today is TOR (The Onion Router), it was originally researched and developed by branches of the US government for protecting their communication over the internet. TOR doesn't make any guarantee of perfect anonymity, but it is more than enough for the average user who isn't hyper paranoid. The general idea of onion routing, used by TOR, is a design that is based on using multiple proxy servers for each request; however, services known as VPN provide a single layer of anonymity, basically a hosted proxy service, which is perfect for the every day user.

#Design
The original design document can be found here: [https://github.com/tritenour01/Onion-Router/wiki/Design-Doc](https://github.com/tritenour01/Onion-Router/wiki/Design-Doc)

##Discussion
The areas that I would work on my design if given more time are:
* Security
* Protocol Between Nodes
* Points of Failure
* Multiple Protocols

###Security
The lack of security features in my design, other than some very basic and easily breakable features, is mainly due to my lack of knowledge and experience in this area. The major flaws are routers proving identity to each other on connection creation and protection against router input and output analysis, such as timing attacks. The router identity problem can be solved by using a challenge similar to the one used for the lookup server. The main issue caused being if the router is an impostor is damage can be done to the network and data integrity. attacks like timing attacks are one of the major attacks against a network like this, when a packet enters then immediately exits the packet can be tracked from source to destination, nullifying all anonymity efforts. This attack is especially dangerous when the packets are not of uniform size, like in my system. A common solution to this problem is ensuring every packet is the same size and randomizing sending responses after receiving a packet, that way the input and output cannot be easily directly mapped to each other. 

###Protocol Between Nodes
The protocol used for router-lookup and client/router-router communication wasn't included in my design, as a result I didn't consider it until implementation. Having this information properly documented before starting development would have made to the implementation process far easier by reducing the unknowns. The lack of documentation in this area means that the source code is ultimately the documentation and finding information or changing the protocol won't be as easy.
 
###Points of Failure
A major issue with my design, which I discuss in evaluation document, is the existence of single points of failure which are a death wish for a distributed system. This is mainly because of the simplicity of my design resulting from the time allows for the project. If given more time I would address this major issue.

###Multiple Protocols
My design specifically targets the HTTP protocol to keep everything simple, but this doesn't work in the real world since most sites use https. any major anonymity system should implement more general tcp handling which would support all protocols built on top of tcp and custom protocols created by the user.

#Implementation
The system was implemented completely in Java without the use of external libraries. The implementation does vary slightly from the original design, I will discuss all the major differences in the design analysis section. It is easily deployable, requiring minimal configuration using a properties file and the creation of RSA keys. The Maven build system was used for the four projects that make up the system, lookup, client, router, and shared.

##Discussion
The reason I used Java was to gain experience with the language and because I know it has a large base of reliable libraries for implementing a network based application. If I was to seriously consider other languages I would lean towards nodeJS, which I have some experience with, also GO and python. NodeJS and GO are known for being good for network based applications, but NodeJS runs on a single thread so expensive operations like encryption are an issue. regardless of language the deployability and configurability must be retained to allow for a large number of nodes to be created with ease.

#Evaluation
The document containing my evaluation and analysis of the system's performance and implementation is located here: [https://github.com/tritenour01/Onion-Router/wiki/Analysis-and-Evaluation](https://github.com/tritenour01/Onion-Router/wiki/Analysis-and-Evaluation)

##Discussion
For my performance testing I was somewhat lazy by running all routers on my laptop instead of running them on a platform like AWS. Since then I have gained experience with AWS and if I did it again I would definitely try to automate the deployment process and run the test on a larger scale in the cloud. The test wasn't as accurate because of the cpu bottleneck on my laptop and a potential bug that caused requests to fail sporadically. The Evaluation was still a good way to show just how slow the encryption/decryption step really is and how it performs in a limited environment.

#References
http://www.onion-router.net/Publications/CACM-1999.pdf

http://ntrg.cs.tcd.ie/undergrad/4ba2.05/group10/

https://gitweb.torproject.org/torspec.git/tree/tor-spec.txt

https://svn.torproject.org/svn/projects/design-paper/tor-design.html
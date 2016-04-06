#The Problem
In the recent years internet privacy has become a much bigger issue, causing anonymity systems such as VPN and TOR to become more popular. While anonymity systems don't provide perfect protection of your data, which is why HTTPS is recommended, they provide at least one layer of anonymity between you and the destination. This layer of anonymity means that the destination server doesn't know know who you are, but the intermediate server does, which is why the best anonymity systems are large networks of servers. A large network means many layers of anonymity and each server should have a hard time distinguishing between a source and intermediate participant in the network.

#Related Work
Years of research and implementation has been done in the area of anonymity networks, you can find the documents I consulted while designing my system in the references. The most well known network today is TOR (The Onion Router), it was originally researched and developed by branches of the US government for protecting their communication over the internet. TOR doesn't make any guarantee of perfect anonymity, but it is more than enough for the average user who isn't hyper paranoid. The general idea of onion routing, used by TOR, is a design that is based on using multiple proxy servers for each request; however, services known as VPN provide a single layer of anonymity, basically a hosted proxy service, which is perfect for the every day user.

#Design
The original design document can be found here: [https://github.com/tritenour01/Onion-Router/wiki/Design-Doc](https://github.com/tritenour01/Onion-Router/wiki/Design-Doc)

##Discussion
The areas that I would work on my design if given more time are:
*Security
*Protocol Between Nodes
*Points of Failure

###Security
###Protocol Between Nodes
###Points of Failure

#Implementation
The system was implemented completely in Java without the use of external libraries. The implementation does vary slightly from the original design, I will discuss all the major differences in the design analysis section. It is easily deployable, requiring minimal configuration using a properties file and the creation of RSA keys. The Maven build system was used for the four projects that make up the system, lookup, client, router, and shared.

#Evaluation
The document containing my evaluation and analysis of the system's performance and implementation is located here: [https://github.com/tritenour01/Onion-Router/wiki/Analysis-and-Evaluation](https://github.com/tritenour01/Onion-Router/wiki/Analysis-and-Evaluation)

#References
http://www.onion-router.net/Publications/CACM-1999.pdf

http://ntrg.cs.tcd.ie/undergrad/4ba2.05/group10/

https://gitweb.torproject.org/torspec.git/tree/tor-spec.txt

https://svn.torproject.org/svn/projects/design-paper/tor-design.html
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
Due to the test being run on my laptop the processing power of each router was loser than if they were each run on a separate machine. The The main results from this test are how slow the encryption is and the system starts breaking at around 100 simultaneous requests. The encryption would be much faster if the payload wasn't so large, the entire google.com webpage. As for the requests being lost, I am unsure why it is occurring and further investigation would be required.
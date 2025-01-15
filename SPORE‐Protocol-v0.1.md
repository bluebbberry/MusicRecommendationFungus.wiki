SPORE – Self-Propagating Ontological Resource Exchange Protocol

![https://camo.githubusercontent.com/1c216bcc1276822f700018a4cf5e44cdbd5ece622e7d719352127d65e6adef34/68747470733a2f2f63646e2e73686f706966792e636f6d2f732f66696c65732f312f303030332f303034312f373033382f66696c65732f4c6966656379636c655f477265656e5f56332e706e673f763d31363136313836313938](https://camo.githubusercontent.com/1c216bcc1276822f700018a4cf5e44cdbd5ece622e7d719352127d65e6adef34/68747470733a2f2f63646e2e73686f706966792e636f6d2f732f66696c65732f312f303030332f303034312f373033382f66696c65732f4c6966656379636c655f477265656e5f56332e706e673f763d31363136313836313938)

## Terms and Definitions

- Mycelial hashtags: hashtags over which the fungus compares different fungus groups against one another. The fungus compares at the end of an epoche if the other fungus group with the other hashtag is doing better and whether to switch makes sense.
- Nutrial hashtag: hashtag of the fungus current learning group. Used for sharing the state of the learning group to other fungus, who might listen in from other mycelial hashtags
- Fediverse/Social web: server communicating over federated protocols
- Semantic web: web resources with linked data (usually based on RDF)
- Decentralized federated learning: method that doesn't need a central data centre. Computations are distributed.

## Protocol

Every participating node runs the following protocol, which consists of two main stages:

1. **LOOK FOR NEW FUNGUS-GROUP TO JOIN**
2. **TRAIN UNTIL CHANGE OF FUNGUS-GROUP**

Now the different stages in detail:

### 1. LOOK FOR NEW FUNGUS-GROUP TO JOIN

- 1.1 **INITIALISATION:** read config and information of running calculation from nutrial hashtag
- 1.2 **REQUEST-TO-JOIN:** anounce request for joining the next training epoche to nutrial hashtag
- 1.3 **ACCEPT-JOIN (Fallback: TRY NEW HASHTAG, then 1):** if received join-request, it also contains necessary information to join the calculation

### 2. TRAIN UNTIL CHANGE OF FUNGUS-GROUP

- 2.1 **RUN CURRENT LEARNING PROTOCOL:** based on the learning protocol that was agreed on, do training, which results in a new model (either by directly sharing models or by sharing updates between nodes)
- 2.2 **DEPLOY MODEL AND WAIT TO AGGREGATE USER FEEDBACK:** deploy model ("fungus-fruit") and wait for user feedback (which is generated through user-interaction)
- 2.3 **END OF LEARNING:** calculate performance/fitness based on user feedback and other agreed on criteria (maybe also sources from semantic web or shared data from users e.g. through SOLID pods)
- 2.4 **AGGREGATE RESULT FROM OTHER NODES:** aggregate result and adapt own behaviour based on that
- 2.5 **WRITE RESULT TO SEMANTIC WEB:** result is written to semantic web
- 2.6 **SHARE LINK TO RESULT ON SOCIAL WEB:** result in semantic web is linked and shared on social web to mycelial hashtags (with link to current nutrial hashtag)
- 2.7 **DECIDE WHETHER TO SCRAPE FOR MYCELIAL HASHTAGS**: decide based on performance whether to scrape the Fediverse for new mycelial hashtags
- 2.8 **PREPARE NEW ROUND**: see through incoming join-requests and decide which should join
- 2.9 **READ RESULT FROM MYCELIAL HASHTAGS AND DECIDE TO SWITCH LEARNING-GROUP/MODEL:** Based on user feedback and overall performance, decide whether to switch or to stay (stay: back to 4., switch: change nutrial hashtag and go back to 1.)
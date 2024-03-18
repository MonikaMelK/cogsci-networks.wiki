# Background

It was a final project for the course Cognitive Processes Modelling II at UW. I did this project together with Ada (@ ).
The aim of the study was to create a model showing connections between UW master degree Cognitive Science students.
Forming a network is an important part of a student’s experience, and it was interesting to see if people are very
sparsely connected despite being a part of a small group (as there were around 30 students in the first year MA).

The project was composed of 2 parts: gathering data via a survey, and modelling the network.
Survey was distributed online via social media channels: mainly fb-groups and individual messages to our colleagues.
The data from the survey was a basis for modelling the network.

# Hypotheses
Prior to gathering the data, there were 2 hypothesis, me and Ada (@) wanted to check:
1. Cognitive Science (K2) students are not evenly connected with each
other.
2. There are 2 aspects that support creating connections:
* Having studied undergraduate cognitive science (K1) (previously established relations)
* Speaking Polish as native language vs. not using Polish

# Survey info
* Questionnaire prepared in Qualtrics
* Link distributed in 2 Messenger groups: CogSci students & CogSci 22/23
* Survey was open 30.05-7.06.2023
* 22 full responses
* Names given in the survey were anonymised by hashing (since we asked for full name and surname and we wanted to assure, during the network modelling we won't be aware who is who)
 
## Survey questions
1. What’s your name and surname?
2. Which year student are you?
3. What is your native language?
4. Please list all the people (name and surname or initial) you had direct contact with in the last two weeks. (direct contact = you talked in
5. person, via any messaging app or participated in a group discussion together with the person)
6. Which of the means of communication you use to contact your classmates? 
* talking in person
* phone (calls or texts)
* messenger
* discord
* email
* other - please indicate

# Models and metrics
Two models were created:
1. Showing the network of all students mentioned in the survey
2. Showing the network of students who filled the survey and provided information about their native language and whether they have studied undergraduate
cognitive science at the University of Warsaw

# Analysis
The analysis was devided into 3 parts:
1. Large network (all mentionned students)
2. Subnetwork (students who filled survey)
3. Simulation of propagation of information

# Results

1. Large network
<img of network of cog sci students>

## Clustering coefficient
The clustering coefficient is a measure of how interconnected or clustered the nodes in a network are. It quantifies the degree to which nodes in a network tend to form clusters or groups.

In social networks, the clustering coefficient can provide insights into the presence of social cohesion or cliques. It measures the likelihood that two neighbors of a node are also connected to each other. A higher clustering coefficient indicates a higher tendency for nodes to form clusters and for connections to be present among neighbors.

1.Large network

<img of clustering coefficient disitribution>
An average clustering coefficient of 0.40 indicates a relatively high level of clustering or local connectivity in the network. On average 40% of possible connections between the neigbhors of a node are present in the network. Overall, it means a tendency for the nodes to form tightly interconnected clusters.

2. Subnetwork

```

## Transitivity
Transitivity is the structural measure. It shows how innterconnected a graphs in in terms of a ratio of actual possible connections. Transitivity is the ratio of all triangles over all possible triangles. A possible triangle exists when one person knows two people.

1.Large network
Triadic closure: 0.4934346924671735

2. Subnetwork

```

## Degree distribution

1.Large network

Degree distribution refers to the probability distribution of the degrees (number of connections) of nodes in a network.
Number of nodes: 45 Number of edges: 203 Average degree is the average number of connections per node in the network. In this network each individual has approximately 9 contacts. Skwed distribution

2. Subnetwork

```

## Degree centrality

Centrality measures are used to quantify the importance or influence of individual nodes within a network. They provide insights into the structural significance of nodes based on their connectivity and position within the network.

There are several types of centrality measures, including:

**Degree Centrality:** It measures the number of edges connected to a node. Nodes with higher degree centrality are more connected and influential within the network.

**Betweenness Centrality:** It quantifies the extent to which a node lies on the shortest paths between other pairs of nodes. Nodes with higher betweenness centrality act as bridges or mediators in the network's information flow.

**Closeness Centrality:** It measures how close a node is to all other nodes in the network. Nodes with higher closeness centrality can quickly access information from other nodes and have efficient communication.

**Betweenness Centrality:**
The larger the node size, the higher the betweenness centrality of the node, indicating its importance as a bridge in the network.
1. Large network

<img of network based on betweenness centrality>

2. Subnetwork

```

**Degree Centrality:**

1. Large network

<img of network based on network degree centrality>

2. Subnetwork

```

**Closeness Centrality:**

1. Large network

<img of network based on network on closeness centrality>

2. Subnetwork

```

## Modularity
Modularity is a measure of relative density in your network: a community (called a module or modularity class) has high density relative to other nodes within its module but low density with those outside. Modularity gives you an overall score of how fractious your network is, and that score can be used to partition the network and return the individual communities.

1. Large network

<img of network based on modularity Group>

2. Subnetwork

```
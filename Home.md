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
2. Showing the network of students who filled the survey and provided information about their native language and whether they have studied undergraduate cognitive science at the University of Warsaw

# Analysis
The analysis was devided into 3 parts:
1. Large network (all mentionned students)
2. Subnetwork (students who filled survey)
3. Simulation of propagation of information

# Results

1. Large network

![cpm2_230611_large_network_1](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/f7b88ab0-9aa8-42f6-8a1b-2232bb9d2716)

2. Subnetwork

![cpm2_230611_network_kawai_kanawa_labels](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/19e2a54e-d5a9-4baf-98d2-cbe6d551a3db)


**Density**
The ratio of actual edges in the network to all possible edges in the network. A density value close to 1 indicates a highly connected network, while a value close to 0 indicates a sparsely connected network.

This network's value is 0.50 so it is moderately connected.


## Clustering coefficient

The clustering coefficient is a measure of how interconnected or clustered the nodes in a network are. It quantifies the degree to which nodes in a network tend to form clusters or groups.

In social networks, the clustering coefficient can provide insights into the presence of social cohesion or cliques. It measures the likelihood that two neighbors of a node are also connected to each other. A higher clustering coefficient indicates a higher tendency for nodes to form clusters and for connections to be present among neighbors.

1.Large network

![cpm2_230611_clustering_coefficient](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/ce20b36f-0e99-4862-8935-33d7fcda5f59)
An average clustering coefficient of 0.40 indicates a relatively high level of clustering or local connectivity in the network. On average 40% of possible connections between the neigbhors of a node are present in the network. Overall, it means a tendency for the nodes to form tightly interconnected clusters.

2. Subnetwork

![cpm2_230611_clutering_coffecient_distribution](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/2c8e0efa-241c-4b0d-b6a0-e16955e2ec01)
An average clustering coefficient of 0.7 indicates a relatively high level of clustering or local connectivity in the network. On average 70% of possible connections between the neigbhors of a node are present in the network. Overall, it means a tendency for the nodes to form tightly interconnected clusters.


## Transitivity

Transitivity is the structural measure. It shows how innterconnected a graphs in in terms of a ratio of actual possible connections. Transitivity is the ratio of all triangles over all possible triangles. A possible triangle exists when one person knows two people.

1.Large network
Triadic closure: 0.4934346924671735

2. Subnetwork
An average clustering coefficient of 0.7 indicates a relatively high level of clustering or local connectivity in the network. On average 70% of possible connections between the neigbhors of a node are present in the network. Overall, it means a tendency for the nodes to form tightly interconnected clusters.
Triadic closure: 0.6468315301391035


## Degree distribution

Degree distribution refers to the probability distribution of the degrees (number of connections) of nodes in a network.

1.Large network

![cpm2_230611_degree_distributin](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/ceb486fa-f05a-406e-acbd-7af97012c3b8)
Number of nodes: 45 Number of edges: 203 Average degree is the average number of connections per node in the network. In this network each individual has approximately 9 contacts. Skwed distribution

2. Subnetwork

![cpm2_230611_degree_distribution](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/29b5d20b-2e0e-4ce1-825c-3d8dbdde85a6)
Number of nodes: 22 Number of edges: 116 Average degree is the average number of connections per node in the network. In this network each individual has approximately 10.5 contacts


## Degree centrality

Centrality measures are used to quantify the importance or influence of individual nodes within a network. They provide insights into the structural significance of nodes based on their connectivity and position within the network.

There are several types of centrality measures, including:

**Degree Centrality:** It measures the number of edges connected to a node. Nodes with higher degree centrality are more connected and influential within the network.

**Betweenness Centrality:** It quantifies the extent to which a node lies on the shortest paths between other pairs of nodes. Nodes with higher betweenness centrality act as bridges or mediators in the network's information flow.

**Closeness Centrality:** It measures how close a node is to all other nodes in the network. Nodes with higher closeness centrality can quickly access information from other nodes and have efficient communication.


**Betweenness Centrality:**
The larger the node size, the higher the betweenness centrality of the node, indicating its importance as a bridge in the network.

1. Large network

![cpm2_230611_2_betweeness_centrality_labels](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/0970edfc-9b34-44d0-9a71-8468a203085d)

2. Subnetwork

![cpm2_230611_betweenness_centrality](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/0a2dff6a-b786-401b-8972-5cc31dc5dd43)


**Degree Centrality:**

1. Large network

![cpm2_230611_2_degree_centrality_colored](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/eda29245-210b-4759-8ac1-8cf2050f37f9)

2. Subnetwork

![cpm2_230611_network_degree_centrality](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/b6f0f891-afd7-41e6-b7cc-48538fc11449)


**Closeness Centrality:**

1. Large network

![cpm2_230611_2_closseness_centrality_colored](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/e8fd5465-d267-497c-8fb1-6dfe83248a47)

2. Subnetwork

![cpm2_230611_closeness_centrality](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/65f52a61-9461-416c-b03a-16cd07561add)


## Modularity

Modularity is a measure of relative density in your network: a community (called a module or modularity class) has high density relative to other nodes within its module but low density with those outside. Modularity gives you an overall score of how fractious your network is, and that score can be used to partition the network and return the individual communities.

1. Large network

![cpm2_230611_modularity](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/11a49cb5-806d-4180-8dde-46d17ebdfeb5)

2. Subnetwork

![cpm2_230611_modularity](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/e7b97554-ec8e-4a51-9ad9-12b593f71b93)

# Hypotheses

To remind, there were 2 hypothesis, me and Ada (@) wanted to check:
1. Cognitive Science (K2) students are not evenly connected with each
other.
2. There are 2 aspects that support creating connections:
* Having studied undergraduate cognitive science (K1) (previously established relations)
* Speaking Polish as native language vs. not using Polish

Based on subnetwork:
![xxxhypothesis-](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/91b129c8-fe64-49a5-8cf3-832f9e0ce40f)

Hypothesis:

Based on our initial observations, we posed a hypothesis that Cognitive Science (K2) students are not evenly connected with each other and that there are three aspects that support creating connections:

Having studied undergraduate cognitive science (K1)
Speaking Polish as native language / speaking mostly English

![cpm2_230611_community](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/45743c67-0328-422e-b680-f9e49b3c5bbb)


1. hypothesis = "People who studied cog-sci BA (yes) will be more connected"

Observed measure: The observed measure of 9.0 suggests that there are 9 connections within the subgraph of nodes who studied cog-sci BA (yes) in the original network.

Permutation p-value:p-value of 0.82 indicates that in the randomized networks (permutations), the number of connections within the subgraph of nodes who studied cog-sci BA (yes) is equal to or greater than the observed measure in approximately 83% of the permutations.

Therefore, we do not have strong evidence to support the hypothesis that people who studied cog-sci BA (yes) tend to be more connected in the network.


2. hypothesis = "People speaking Polish as native language will be more connected"

Observed measure: The observed measure of 9.533 suggests that there is a higher level of connectivity within the subgraph of nodes who speak Polish as their native language in the original network.

Permutation p-value: The permutation p-value of 0.951 indicates that in the randomized networks (permutations), the level of connectivity within the subgraph of nodes who speak Polish as their native language is greater than 0.05, so this is not sufficient to reject the null hypothesis. We cannot conclude that people speaking Polish are more connected in the network.

# Flow of information

https://towardsdatascience.com/social-network-analysis-from-theory-to-applications-with-python-d12e9a34c2c7

Information diffusion process may resemble a viral spread of a disease. In the Independent Cascade model, each of the node’s active neighbors has a probabilistic and independent chance to activate the node.

One node is set as "infected" and able to spread, in this case, the information. Because this social network edges are non directional, any node that is a neighbor of an "infected" node has an equal chance to receive, the information.

Eigenvector centrality is a measure of the influence or importance of a node in a network. It assigns a score to each node based on the concept that connections to high-scoring nodes contribute more to the score of a node. Nodes with higher eigenvector centrality are considered more influential in the network.

We decided to run 4 simulations, the choice of the first infected node was accordingly to its influence in the network. The measurement of which is the Eigenvector Cenrality.

Name: 58a2a8 | Eigenvector Centrality: 0.25
Name: c5e3a5 | Eigenvector Centrality: 0.23
Name: 3c8058 | Eigenvector Centrality: 0.12
Name: ab5e9a | Eigenvector Centrality: 0.30

So to carry out the simulation, one node was chosen to observe the spread of information:

Name: ab5e9a | Eigenvector Centrality: 0.30
No. of iterations: 10

![ab5e9a-230612-it-1](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/41d7e196-af84-4214-ab5f-e01df35ca743)
![ab5e9a-230612-it-2](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/08527a17-0c45-48ca-8406-0a10010c3c66)
![ab5e9a-230612-it-3](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/ff43b3d4-feeb-4b8e-8b30-be790f7fe5b3)
![ab5e9a-230612-it-4](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/c040b3e7-4bf4-4476-975b-5a67272f5937)

Name: c5e3a5 | Eigenvector Centrality: 0.23
No. of iterations: 10
![c5e3a5-230612-it-1](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/c63b4444-4ffc-43d1-871c-3548ec1969a7)
![c5e3a5-230612-it-2](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/42143e0a-4c57-479a-8467-e9dbeabb088a)
![c5e3a5-230612-it-3](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/93067284-38c3-45e6-aef0-83a012f43883)
![c5e3a5-230612-it-4](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/0cf7efea-d765-446c-9063-318614ac5470)
![c5e3a5-230612-it-5](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/3eae122b-bd95-46d3-8372-b68e91a05d7a)
![c5e3a5-230612-it-9](https://github.com/MonikaMelK/cogsci-networks/assets/77021521/03685636-d8c4-4845-8937-289b12f00609)
As we see, even after 9 interations, information haven't reached one node.


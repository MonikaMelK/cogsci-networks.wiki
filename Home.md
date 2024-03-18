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
<img of network of cog sci students>

2. Subnetwork
<img of subnetwork of cog sci students>

**Density**
The ratio of actual edges in the network to all possible edges in the network. A density value close to 1 indicates a highly connected network, while a value close to 0 indicates a sparsely connected network.

This network's value is 0.50 so it is moderately connected.


## Clustering coefficient

The clustering coefficient is a measure of how interconnected or clustered the nodes in a network are. It quantifies the degree to which nodes in a network tend to form clusters or groups.

In social networks, the clustering coefficient can provide insights into the presence of social cohesion or cliques. It measures the likelihood that two neighbors of a node are also connected to each other. A higher clustering coefficient indicates a higher tendency for nodes to form clusters and for connections to be present among neighbors.

1.Large network

<img of clustering coefficient disitribution>
An average clustering coefficient of 0.40 indicates a relatively high level of clustering or local connectivity in the network. On average 40% of possible connections between the neigbhors of a node are present in the network. Overall, it means a tendency for the nodes to form tightly interconnected clusters.

2. Subnetwork

<img of clustering coefficient disitribution>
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

<img of degree distribution>
Number of nodes: 45 Number of edges: 203 Average degree is the average number of connections per node in the network. In this network each individual has approximately 9 contacts. Skwed distribution

2. Subnetwork

<img of degree distribution>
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

<img of network based on betweenness centrality>

2. Subnetwork

<img of network based on betweenness centrality>


**Degree Centrality:**

1. Large network

<img of network based on network degree centrality>

2. Subnetwork

<img of network based on network degree centrality>


**Closeness Centrality:**

1. Large network

<img of network based on network on closeness centrality>

2. Subnetwork

<img of network based on network on closeness centrality>


## Modularity
Modularity is a measure of relative density in your network: a community (called a module or modularity class) has high density relative to other nodes within its module but low density with those outside. Modularity gives you an overall score of how fractious your network is, and that score can be used to partition the network and return the individual communities.

1. Large network

<img of network based on modularity Group>

2. Subnetwork

<img of network based on modularity Group>

# Hypotheses

To remind, there were 2 hypothesis, me and Ada (@) wanted to check:
1. Cognitive Science (K2) students are not evenly connected with each
other.
2. There are 2 aspects that support creating connections:
* Having studied undergraduate cognitive science (K1) (previously established relations)
* Speaking Polish as native language vs. not using Polish

Based on subnetwork:
<img of network based on modularity group with large legend>

Hypothesis:

Based on our initial observations, we posed a hypothesis that Cognitive Science (K2) students are not evenly connected with each other and that there are three aspects that support creating connections:

Having studied undergraduate cognitive science (K1)
Speaking Polish as native language / speaking mostly English

<img of network based on community>

`# Define the hypothesis
hypothesis = "People who studied cog-sci BA (yes) will be more connected"

# Get the attributes for all nodes
language = nx.get_node_attributes(G, 'language')
cog_sci_ba = nx.get_node_attributes(G, 'cog1')

# Extract the subgraph of nodes who studied cog-sci BA (yes)
ba_yes_nodes = [node for node, attr in cog_sci_ba.items() if attr == 'Yes']
subgraph_ba_yes = G.subgraph(ba_yes_nodes)

# Calculate the observed network measure (e.g., average degree)
observed_measure = np.mean([G.degree[node] for node in subgraph_ba_yes])

# Perform permutation test
num_permutations = 1000
permutation_measures = []

for _ in range(num_permutations):
    # Randomly shuffle the attribute values while keeping the network structure intact
    shuffled_ba = np.random.permutation(list(cog_sci_ba.values()))
    shuffled_ba_dict = {node: attr for node, attr in zip(G.nodes(), shuffled_ba)}

    # Create a shuffled network based on the shuffled attribute values
    shuffled_network = nx.Graph(G)
    nx.set_node_attributes(shuffled_network, shuffled_ba_dict, 'cog_sci_ba')

    # Extract the subgraph of nodes who studied cog-sci BA (yes) in the shuffled network
    shuffled_ba_yes_nodes = [node for node, attr in shuffled_network.nodes(data=True) if 'cog_sci_ba' in attr and attr['cog_sci_ba'] == 'Yes']
    shuffled_subgraph_ba_yes = shuffled_network.subgraph(shuffled_ba_yes_nodes)

    # Calculate the measure for the shuffled subgraph
    shuffled_measure = np.mean([shuffled_network.degree[node] for node in shuffled_subgraph_ba_yes])
    permutation_measures.append(shuffled_measure)

# Calculate p-value
p_value = np.mean(np.array(permutation_measures) >= observed_measure)

# Print the results
print(f"Hypothesis: {hypothesis}")
print(f"Observed measure: {observed_measure}")
print(f"Permutation p-value: {p_value}")`


Observed measure: The observed measure of 9.0 suggests that there are 9 connections within the subgraph of nodes who studied cog-sci BA (yes) in the original network.

Permutation p-value:p-value of 0.82 indicates that in the randomized networks (permutations), the number of connections within the subgraph of nodes who studied cog-sci BA (yes) is equal to or greater than the observed measure in approximately 83% of the permutations.

Therefore, we do not have strong evidence to support the hypothesis that people who studied cog-sci BA (yes) tend to be more connected in the network.

`# Define the hypothesis
hypothesis = "People speaking Polish as native language will be more connected"

# Get the attributes for all nodes
polish = nx.get_node_attributes(G, 'language')

# Extract the subgraph of nodes who studied cog-sci BA (yes)
polish_yes_nodes = [node for node, attr in polish.items() if attr == 'Polish']
subgraph_polish_yes = G.subgraph(polish_yes_nodes)

# Calculate the observed network measure (e.g., average degree)
observed_measure = np.mean([G.degree[node] for node in subgraph_polish_yes])

# Perform permutation test
num_permutations = 1000
permutation_measures = []

for _ in range(num_permutations):
    # Randomly shuffle the attribute values while keeping the network structure intact
    shuffled_polish = np.random.permutation(list(polish.values()))
    shuffled_polish_dict = {node: attr for node, attr in zip(G.nodes(), shuffled_polish)}

    # Create a shuffled network based on the shuffled attribute values
    shuffled_network = nx.Graph(G)
    nx.set_node_attributes(shuffled_network, shuffled_polish_dict, 'language')

    # Extract the subgraph of nodes who studied cog-sci BA (yes) in the shuffled network
    shuffled_polish_yes_nodes = [node for node, attr in shuffled_network.nodes(data=True) if
                             'language' in attr and attr['language'] == 'Polish']
    shuffled_subgraph_polish_yes = shuffled_network.subgraph(shuffled_polish_yes_nodes)

    # Calculate the measure for the shuffled subgraph

    shuffled_measure = np.mean([shuffled_network.degree[node] for node in shuffled_subgraph_polish_yes])
    permutation_measures.append(shuffled_measure)

# Calculate p-value
p_value = np.mean(np.array(permutation_measures) >= observed_measure)

# Print the results
print(f"Hypothesis: {hypothesis}")
print(f"Observed measure: {observed_measure}")
print(f"Permutation p-value: {p_value}")`

Observed measure: The observed measure of 9.533 suggests that there is a higher level of connectivity within the subgraph of nodes who speak Polish as their native language in the original network.

Permutation p-value: The permutation p-value of 0.951 indicates that in the randomized networks (permutations), the level of connectivity within the subgraph of nodes who speak Polish as their native language is greater than 0.05, so this is not sufficient to reject the null hypothesis. We cannot conclude that people speaking Polish are more connected in the network.



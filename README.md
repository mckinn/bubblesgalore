# Welcome to Bubbles Galore - A stand-alone quasi-mind-map tool

# Description
This is a stand-alone HTML page that is run from your filesystem that creates a collection of linked nodes and edges.  The intent is to support creative thinking about ideas or concepts and their interrelationships.  **this is intended for local file system hosting only and has not been evaluated from a security perspective**

## Running the tool
1. open the graphit.html tool in your favorite browser from your filesystem
2. play to your heart's content.

## Capabilities
Basically this page allows the creation and interlinking of nodes in a graph, and distributes the nodes on the canvas based on some pretty loose physics.  Additionally, at the page level, in the bottom left there is a button that allows the creation of notes that are associates with the entire graph.

### Operations
- select a node by clicking on it
- deselect the currently selected node and related edge(s) by selecting whitespace ( be careful when typing whitespace: the 'w is close to the 's')
- selecting a link by selection of one node and then the other

### Nodes
- creation of Nodes - if no Node is selective, filling in the characteristics and selecting "Add Node".  Node actions include:
- Naming Nodes
- Coloring of Nodes,  and Highlighting of the Node name
- Adding text notes to Nodes
- Assigning layers to Nodes
All nodes characteristics can be modified, and the node can be deleted,  if the node is selected.

### Edges
- creation of edges: if nothing is selected, selecting a node and then the one it is to be connected to, filling out the characteristics, and then selecting "Add Edge".  Edge characteristic include 
- Source and Target - the interconnected nodes.   Established at the time of node interconnection
- Label - applying meaning to the edge
- Arrow Style - allowing apparent directionality
- Edge Rest Length , allowing for input into the overall shape of the final graph
- Attraction Force (Stiffness) - controlling springiness of the inter-node distance 
All edge characteristics can be modified if the edge is selected.  The Edge Display Mode allows the display of text, line length, both or none of the above.
Edge deletion is possible for selected Edges. 

## Settings
- Node Repulsion - force that keeps elements from colliding (falling in to the black hole) when they do not have explicit edges between them
- Central Gravity - attractive force that pulls nodes together, and governs the overall shape of the graph (the black hole)
- Sub-tree Focus Emphasis - a highlighting function that emphasizes clusters of nodes.  The emphasis extends n links from the selected node
- Layer Visibility Filter - this tool allows to assign layer numbers to nodes.  The tool will display all layers at or above the `Layer Visibility Filter`

## Saving your work
Import and export of JSON files describing the graph is possible to the local file system.

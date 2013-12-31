Welcome to the **CellBrowser** wiki!

CellBrowser is a web-based application that allows researchers to easily model, integrate, visualize and analyze biological networks. CellBrowser implements several networks and functional analysis, more and new analysis are easily integrated through the plugin framework developed. Some of the main features implemented include: importing local or remote files (most common formats are supported), loading attributes files for nodes and edges that allow researchers to filter and select subnetworks, several layouts available through Graphviz package, an analysis plugin framework to easily extend the core functionality, an user registration to save and store sessions remotely so users can work from several computers. A plugin framework has been developed to be able to add new analysis to CellBrowser. Analysis are mainly developed by us, but third-party developers are invited to add more plugins. 

CellBrowser is implemented using HTML5 and SVG open standards, thus it runs in modern web browsers without any other plugin or technology such as Flash or Java Applets. Therefore, no installation or updates is needed, all computation is executed in our servers and biological data is taken from CellBase web services, so users can build up their networks from Reactome or IntAct data, or visualize rich widgets containing many relevant information about genes or proteins such as miRNA, TFBS or mutations. This architecture makes CellBrowser easily embeddable in any web application such as RENATO.


## Tutorial
In the [Tutorial](wiki/tutorial) you will learn how to use CellBrowser web application. Tutorial covers main functionality such as:
* creating an account
* user interface functionality
* importing an existing network
* how to build a custom network
* importing an attribute file
* running analysis plugins
A worked example has been developed...

## Plugins
A plugin framework has been developed to be able to add new analysis to CellBrowser. A complete plugin list can be found here Plugins. Analysis are mainly developed by us, but third-party developers are invited to add more plugins. Plugins have been organized into four categories:
* Import: these plugins will permit researchers to import a network from a local or remote file, most common formats are allowed such us SIF. Users can also import Reactome networks.
* Network analysis: these plugins will permit researchers to analyze network characteristics as topological parameters, to calculate dijkstra algorithm and to obtain the network cellular localization of the molecules as others network analysis plugins.
* Functional Enrichment: these plugins will be related to analyze the functions that are represented in the network using Gene Ontology as reference and other databases as human gene-disease databases.
* Pathway-based analysis: this section will contain the plugins related to KEGG pathways information.
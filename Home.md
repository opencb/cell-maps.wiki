Welcome to the **CellMaps** wiki! Here you will find all the documentation needed to work with CellMaps.

[CellMaps](http://cellmaps.babelomics.org/) is an open source HTML5 web-based application that allows researchers to easily **model, visualize, integrate data and analyse biological networks** inside a web browser. It has been designed in a modular fashion to be easily integrated into different web sites, and implemented using modern web technologies to be interactive even when large networks with thousands of nodes are loaded.

![image cell](wiki/images/cell.png)


CellMaps implements several networks and functional analysis, but also more and new analysis can be easily integrated through the plugin framework developed. Some of the main features implemented include: importing local or remote files (most common formats are supported), loading attributes files for nodes and edges that allow researchers to filter and select subnetworks, several layouts available from d3js.org, an analysis plugin framework to easily extend the core functionality, an user registration to save and store sessions remotely so users can work from several computers.

CellMaps is implemented using HTML5 and SVG open standards, thus it **runs in modern web browsers** without any other plugin or technology such as Flash or Java Applets. Therefore, **no installation or updates is needed**, all computation is executed in our servers and biological data is taken from CellBase web services, so users can build up their networks from Reactome or IntAct data, or visualize rich widgets containing many relevant information about genes or proteins such as miRNA, TFBS or mutations. This architecture makes CellMaps easily embeddable in any web application such as RENATO.

Along this wiki you will find the following sections describing all CellMaps functionalities:
* [[Home]]
* [[Goals and Motivation]]
* [[How it works]] Describes the main web elements and what you can do with each one.
* [[Loading Networks and Attributes]] Tutorial about how to load or create networks and attributes with examples.
* [[Network and attributes visualization]] Describes how to configure the visual style of the network and use the network attributes.
* [[Analysis]] List and description of available analysis
* [[Gallery]]
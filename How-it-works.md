***

* [Menu bar](how-it-works#wiki-menu-bar)
* [Tool bar](how-it-works#wiki-tool-bar)
* [Visualization settings box](how-it-works#wiki-visualization-settings-box)
* [Network viewer](how-it-works#wiki-network-viewer)

***


CellMaps web comprises four components (see image below). From the top to the bottom: 

1. [Menu bar](how-it-works#wiki-menu-bar), which has the menus for the three main CellMaps functions.
2. [Tool bar](how-it-works#wiki-tool-bar), which includes the options for commonly used functions like editing and configuring the network layouts and its elements.
3. [Network viewer](how-it-works#wiki-network-viewer), the visualization window that displays the network.
4. [Visualization settings box](how-it-works#wiki-visualization-settings-box) (on the right), which allows to configure the default network visualization and to integrate attributes information. 


![overview cellbrowser](../wiki/images/overview.png)


***


# Menu bar

The menu bar has three elements, which takes the three general function menus. 

![menubar image](../wiki/images/menubar.png)

### File

The File menu contains the basic functionality for file management like opening and saving CellMaps **sessions** as .json files and downloading a snapshot of the current network viewer window as an **image**.

![file menu bar](../wiki/images/file.png)

### Attributes

The Attributes menu allows the users to add and edit additional information of the network and its elements.  These attributes can be imported from an user file, an external database or can be created through 
the edition box (more information in the [[Loading Networks and Attributes]] section). The attributes assigned to the network elements can used to custom the network visual parameters. 

![attributes menu bar](../wiki/images/attributes.png)


### Plugins
The Plugins menu allows users to apply extra functionalities to CellMaps, like performing analysis on the network and its attributes (more information in the [[Plugins]] section).

![plugins](../wiki/images/plugins.png)


***


# Tool bar

Toolbar includes the commonly used functions for editing and configuring the network, nodes and edges. To see the description of each button, put the mouse pointer over and wait momentarily for a tooltip.

![toolbar] (../wiki/images/toolbar.png)


The following table describes each of the toolbar buttons.

Icon | Name | Description
:--: | :--: | :--:
![select mode](../wiki/images/selectmode.png) | Select nodes/edges mode  | Select any element (node /edge)
![background mode](../wiki/images/backgroundmode.png) | Select background image  | Select and move the background images
![add](../wiki/images/add.png) | Add mode | Add Nodes
![Join](../wiki/images/join.png) | Join mode | Join Nodes by an edge
![delete](../wiki/images/deletenode.png) | Delete mode  | Delete the selected node / edge
![Layout](../wiki/images/layout.png) | delete  | Render the whole graph using different algorithms. Default: neato
![select](../wiki/images/select.png) | Select | Select all nodes, all vertices or both
![background](../wiki/images/backgroundbar.png) | Background | Change the color of the background, select a predefined image or upload your own image
![Zoom](../wiki/images/zoombar.png) | Zoom | Increase or decrease the network view
![node name](../wiki/images/nodename.png) | Node Name | Show and edit the name of the selected node
![edge name](../wiki/images/edgename.png) | Edge Name | Show and edit the name of the selected edge
![node shape](../wiki/images/nodeshape.png) | Node Shape | Change the shape of the selected node(s)
![edge shape](../wiki/images/toolbarsymbols/edgeshape.png) | Edge Shape | Change the shape of the selected edge(s)
![size](../wiki/images/size.png) | Size | Change the size of the selected node /edge
![Stroke size](../wiki/images/linewitdh.png) | Stroke size | Change the border size of the selected node/edge(s)
![color](../wiki/images/fillcolor.png) | Color | Change the color of the selected node/edge(s)
![Stroke color](../wiki/images/join.png) | Stroke color | Change the border color of the selected node(s)
![Opacity](../wiki/images/opacity.png) | Opacity  | Changes the transparency of the selected node/edge(s)
![label size](../wiki/images/labelsize.png) | Label size  | Change the font size of the node/edge(s) labels


***

#Visualization settings box

CellMaps allows the user to configure the visual properties of the network elements (either nodes and edges) by assigning a direct parameter value (default) or creating a visual style dependent on the attributes associated to the network elements (attribute dependent)(more information in the [[Network and attributes visualization]] section).

![Visualization settings](../wiki/images/visualizationsettings2.png)


***


# Network Viewer

The Network Viewer Pane displays all the nodes and edges of the network and it is used to arrange and navigate around the elements of the network. The bottom right rectangle indicates the section of the network  displayed in the network viewer window.

![networkviewer](../wiki/images/networkviewer.png)
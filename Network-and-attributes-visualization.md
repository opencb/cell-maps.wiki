***

There are **two ways** of configuring network visualization:

* [Visualization settings box](Network-and-attributes-visualization#wiki-visualization-settings-box) to configure the general visual properties of the network elements (either nodes and edges). You can either set a uniform configuration (default) or use the data attributes to create a visual style according them (attribute-dependent). 
* [Toolbar](Network-and-attributes-visualization#wiki-toolbar) to configure a subset of selected nodes or edges and also the background.

***


##Visualization settings box


Visualization settings box is located at the right side of CellMaps (red region in the image). 

![overview cellbrowser](../wiki/images/overview.png)

If you can not see it, go to Attributes in the menu bar and clic on 'Node/Edge visualization settings':

![Display visualization settings](../wiki/images/show_visualizationsettings_box.png) 

It looks like the image below, and contains two boxes, one for nodes and the other for edges:

![Visualization settings num](../wiki/images/visualizationsettings2.png)

In each box, you have the visualisation parameters available for each element. You can configure the visual style by selecting a default value for each parameter (default) or make the visual style dependent on the attribute data (attribute-dependent). See the sections below for more information about each option.

![Visualization settings info](../wiki/images/visualizationsettings_info.png)



### Default

To configure the default visual style of your network, select the element (nodes or edges) and assign a value to the visual parameter in the second column box. 

![Visualization settings default](../wiki/images/visualizationsettings1.png)

### Attribute-dependent

To make the visualization dependent on a given attribute, click on the third column box (see in the image the tool button). A window will appear (see the image below), where you can select the attribute name. You have to tell Cellmaps the attribute type (categorical or continuous) and indicate whether is a string or a list of elements. Finally, you can assign a visual parameter (render value) to each attribute value or even use the attribute value directly (see the example below).

![Visualization settings attr](../wiki/images/visualizationsettings_use2.png)

<!--In order to assign the same configuration to several attribute values, you do not need to do it one by one. You can select multiple attribute values on the form by holding the CTRL key down and selecting multiple values rows in the spreadsheet (see the image below). Once selected the rows, go to the top right box and choose the visual parameter. The visual parameter that you choose will automatically appear as the visual parameter of the selected attribute values.-->

![Visualization settings attr](../wiki/images/visualizationsettings_use1.png)


---

##Toolbar

Toolbar is located at the top side of CellMaps (green region in the image). 

![overview cellbrowser](../wiki/images/overview.png)

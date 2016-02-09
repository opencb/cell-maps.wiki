***

There are **two ways** of configuring the network visualization:

1. [Visualization settings box](Network-and-attributes-visualization#wiki-visualization-settings-box) to configure the general visual properties of the network elements (either nodes and edges). You can either set a uniform configuration (default) or use the data attributes to create a visual style according them (attribute-dependent).
    * [Default] (Network-and-attributes-visualization#wiki-default)
    * [Attribute-dependent] (Network-and-attributes-visualization#wiki-attribute-dependent)
         * [Assign one to one] (Network-and-attributes-visualization#wiki-assign-one-per-one)
         * [Direct mapping] (Network-and-attributes-visualization#wiki-direct-mapping)
         * [Continuous mapping] (Network-and-attributes-visualization#wiki-continuous-mapping)
2. [Toolbar](Network-and-attributes-visualization#wiki-toolbar) to configure a subset of selected nodes or edges and also the background.

***


##Visualization settings box


Visualization settings box is located at the right side of CellMaps (red region in the image). 

![overview cellbrowser](../wiki/images/user_interface0.png)

If you can not see it, go to Attributes in the menu bar and clic on 'Node/Edge visualization settings':

![Display visualization settings](../wiki/images/show_visualizationsettings_box.png) 

Visualization settings box looks like the image below, and contains two boxes, one for nodes and the other for edges:

![Visualization settings num](../wiki/images/visualizationsettings2.png)

In each box, you have the visualisation parameters available for nodes and edges. You can configure the visual style by selecting a default value for each parameter (default) or make the visual style dependent on the attribute data (attribute-dependent). See the sections below for more information about each option.

![Visualization settings info](../wiki/images/visualizationsettings_info.png)



### Default

To configure the default visual style of your network, assign a value to the visual parameter in the second column box. This will be applied globally on your network and will be considered your default configuration. For example, in the image below, we are changing the default node color as blue.

![Visualization settings default](../wiki/images/visualizationsettings1.png)


### Attribute-dependent

CellMaps also offers you the possibility of making the visualization dependent on other data, that is, by means of integrating external data onto your network. The external data that you can associate to either nodes or edges are called **attributes**. Lear more about attributes [here](Loading-and-editing-attributes#wiki-Attributes-and-types).

> NOTE: CellMaps allows you to configure either a simple o more complex advanced visualization dependent on your attributes. The following lines give a general overview of this functionality. For more complex cases, go to [[Advanced visualization]] page.

To make the visualization dependent on a given attribute, click on the third column box (see in the image the tool button). A window will appear (see the image below). Here you have to select the attribute you want to map and tell CellMaps a little bit of info about the type of data and how you want to use it. It is very easy, just follow these **steps**:

1. Select the attribute name. 
2. Indicate the attribute type (categorical or continuous)
3. Indicate how the data should be parsed (as string or a list of elements). If your data is a list of elements, each element should be separated by comma ','.
4. Assign a visual parameter (also called render value). 

![Visualization settings default](../wiki/images/visualizationsettings_attr_steps.png)

There are **three ways to assign a visual parameter** to each attribute value (step **4**):


##### Assign one to one

You can associate a render value to each attribute value using the 'Assign render values to attributes' table. Here, for each parameter value, choose a render value by clicking on the render value box. A pop up or pull-down menu will appear with the disponible options. 

![Visualization settings attr oneXone](../wiki/images/visualizationsettings_attr_oneXone.png)

#####Direct mapping

With this option you can use the attribute value as render value directly by clicking on the 'Apply attribute value directly' button. Note that, for this case, the attribute value should match a render value (if color, then colors in html format; if size, then a integer; etc).

![Visualization settings attr direct](../wiki/images/visualizationsettings_attr_direct.png)

#####Continuous mapping

This case is specific for continuous numeric attributes. Here, you can generate a gradient of render values that will be proportional to your continuous attribute values. Be sure to select continuous in the 'data type' field. Then introduce the range of attribute values to consider and assign a render value to each point in the range. You can add as many intermediate points as you need. A preview of the generated gradient will be displayed in the 'Gradient' box. Once the gradient is set, click 'apply mapping'

![Visualization settings attr cont](../wiki/images/visualizationsettings_attr_cont.png)


<!--In order to assign the same configuration to several attribute values, you do not need to do it one by one. You can select multiple attribute values on the form by holding the CTRL key down and selecting multiple values rows in the spreadsheet (see the image below). Once selected the rows, go to the top right box and choose the visual parameter. The visual parameter that you choose will automatically appear as the visual parameter of the selected attribute values.-->


---

##Toolbar

Toolbar is located at the top side of CellMaps (green region in the image). 

![overview cellbrowser](../wiki/images/overview.png)

Toolbar includes the commonly used functions for editing and configuring the network (first row), nodes and edges (second row). 

![toolbar sections] (../wiki/images/toolbar_edition_sections.png)

   *  In the first row (**network toolbar**), you have all the actions available for the network display such as layouts, rotate, selection, change background color or use an image from file, etc. 
   *  In the second row (**node/edge toolbar**) you have the actions available for editing the selected nodes or edges. Use the 'node/edge' button to switch between both elements. **NOTE** that with the toolbar, actions are only applied to the selected nodes or edges. If you want to assign a default configuration to the whole elements, use the [Visualization settings box](Network-and-attributes-visualization#wiki-visualization-settings-box). 

To see the description of each button, put the mouse pointer over and wait momentarily for a tooltip. The following table describes each of the toolbar buttons.

Icon | Name | Description
:--: | :--: | :--:
![Layout](../wiki/images/layout.png) | Layout  | Render the whole graph using different algorithms. Default: force directed
![background](../wiki/images/backgroundbar.png) | Background | Change the color of the background, select a predefined image or upload your own image
![Zoom](../wiki/images/zoombar.png) | Zoom | Increase or decrease the network view
![node name](../wiki/images/nodename.png) | Node Name | Show and edit the name of the selected node
![edge name](../wiki/images/edgename.png) | Edge Name | Show and edit the name of the selected edge
![node shape](../wiki/images/nodeshape.png) | Node Shape | Change the shape of the selected node(s)
![edge shape](../wiki/images/edgeshape.png) | Edge Shape | Change the shape of the selected edge(s)
![size](../wiki/images/size.png) | Node fill color & size | Change the color and size of the selected node(s)
![Stroke size](../wiki/images/strokecolor.png) | Node stroke color & size | Change the border color and size of the selected node(s)
![Edge size](../wiki/images/linewitdh.png) | Edge fill color & size | Change the color and size of the selected edge(s)
![Opacity](../wiki/images/opacity.png) | Opacity  | Changes the transparency of the selected node/edge(s)
![label size](../wiki/images/labelsize.png) | Label size  | Change the font size of the node/edge(s) labels
![search](../wiki/images/search.png) | Search | Search nodes or edges according the node id or an attribute (ex. node name). Also you can choose the color used to highlight your search (orange by default)

For example, imagine you want to color a subset of nodes. Select them with the mouse and then ...

![Toolbar use](../wiki/images/toolbaruse.png)

... just go to the 'color' button and choose one among the color grid. The same for the rest of features!

![Toolbar use](../wiki/images/toolbaruse2.png)
***

[Networks](Loading-Networks-and-Attributes#wiki-networks)
* [Import networks from your file](Loading-Networks-and-Attributes#wiki-import-networks-from-your-file)
* [Import networks from databases](Loading-Networks-and-Attributes#wiki-import-networks-from-databases)
* [Create your own network](Loading-Networks-and-Attributes#wiki-create-your-own-network)

[Attributes](Loading-Networks-and-Attributes#wiki-attributes)
* [Import attributes from your file](Loading-Networks-and-Attributes#wiki-import-attributes-from-your-file)
* [Import attributes from databases](Loading-Networks-and-Attributes#wiki-import-attributes-from-databases)
* [Create your own attributes](Loading-Networks-and-Attributes#wiki-create-your-own-attributes) 

***


##Networks

### Import networks from your file

You can upload your own network from a xlsx, plain text .txt or a network sif file. Just go to **File** > **Import** > **Network from SIF / XLSX / TXT**. Then, browse your file and select the layout you want to apply to the network. Finally, click **ok**.

**SIF FILE**

If your network is already in sif format, use this option. See the link for more information about the [SIF format](http://wiki.cytoscape.org/Cytoscape_User_Manual/Network_Formats).  
  1. Browse your file. A preview of your data will be displayed in the table.
  2. Click **ok**,

![importnetworkfile](../wiki/images/importnetworkfile.png)
See the example file: [example sif](../wiki/examples/network.sif). This example can be found as the first example in the example section at the menu bar.

**XLSX FILE**
Also, you can upload networks directly from a xlsx file:  
  1. Select the file from your computer 
  2. Indicate in which sheet is your network. 
  3. Indicate which column contains the node source, which one contains the edge type (if any) and the node target. Once you have told CellMaps all these instructions, a preview of your data will be displayed in the table.
  4. Click ok.

![importnetworkfilexlsx](../wiki/images/importnetworkfilexlsx.png)
See the example file: [example xlsx](../wiki/examples/network.xlsx). This example can be found as the first example in the example section at the menu bar.


**TXT FILE**

Finally, you can upload networks directly from a txt file:  
  1. Select the file from your computer 
  2. Indicate which separator are you using to separate the columns/fields. 
  3. Indicate which column contains the node source, which one contains the edge type (if any) and the node target. Once you have told CellMaps all these instructions, a preview of your data will be displayed in the table.
  4. Click ok.
 
![importnetworkfiletxt](../wiki/images/importnetworkfiletxt.png)
See the example file: [example txt](../wiki/examples/network.txt) This example can be found as the first example in the example section at the menu bar.

***

### Import networks from databases

Use a network from an external database by going to **Plugins** > **Import Data** > **Database**. A popup window will appear.  

1. Select the specie you are working with.
2. Introduce the genes for which you want to get the interactions. Here you can either:
   *  Use all nodes from the network you are working with
   *  Use only the selected nodes from the network you are working with
   *  Introduce a list of gene/proteins directly in the text box.
   *  Upload a list of gene/proteins from file.
3. Click **Enter** and the network will appear in the viewer window.

![importnetworkdatabase](../wiki/images/importnetworkdatabase.png)

***

### Create your own network

At the toolbar there are the editor buttons that enables you to build and modify networks interactively by adding and removing nodes and edges onto the viewer window. 

![create net](../wiki/images/create_network.png)

Start adding nodes by activating the **add node** button. Once activated, click on the viewer window to add the node.

![addnode](../wiki/images/addnode.png)

Then, you can add an edge between two nodes by activating the **join nodes** button. To draw the edge, first click on the source node. Then, move the cursor to the target node (a line will follow the cursor) and click again on to create the connection. 

![joinnodes](../wiki/images/joinnodes.png)

Remove nodes and edges by activating the **delete** button and clicking on the element you want to remove.

![delete](../wiki/images/delete.png)


***

## Attributes
### Import attributes from your file

Upload your own attributes by going to **File** > **Import** > **Node / edges attributes**. A window will appear. Browse your file and click OK. Your file must be a **flat text file**, and the different attributes must be separated by a tab. Note that **the first column must contain the name** of the element that will be use to map the attributes.

A preview of your data will appear in the window like a spreadsheet. Select the columns you want to import as attributes. You can change the attribute names by editing the corresponding column header. Finally, you can also allow CellMaps to create new nodes for unrecognized names. 

![importnodeattributes](../wiki/images/importnodeattributes.png)

***

### Import attributes from databases

Import attributes from a bunch of databases through [CellBase](http://docs.bioinfo.cipf.es/projects/cellbase) by going to **Attributes** > **Import Attributes from CellBase**. 

![importattributescellbase](../wiki/images/importattributescellbase.png)


***

### Create your own attributes 

You can create attributes directly on CellMaps by going to **Attributes** > **Edit Node/Edge**. An editor window will appear. To create an attribute, go to **add attribute** and expand the panel. First, write the name of the attribute, second select the attribute type and, finally, assign a default value. To save the attribute click on the apply button. 


![createattributes](../wiki/images/createattributes.png)


If you want to modify multiple attributes, go to **edit multiple attributes** and expand the panel.  First, select the attribute name from the pull-down menu and, secondly, select the rows (nodes or edges) that you want to modify. Write the new attribute value in the box and click on the apply on selected rows button. Alternatively, you can modify directly the editable spreadsheet by double click on the spreadsheet cell and re-write the content. Changes will be automatically saved. 

To remove an attribute, expand the **remove attribute** panel, select the attribute name and click on the apply button. 

***

## Continue your analysis

Once your network and attributes are loaded, you can continue your analysis by setting the visual style of you network (see [[Network and attributes visualization]]) and performing analysis onto it (see [[Analysis]]).
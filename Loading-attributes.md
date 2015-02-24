***

* [Overview: attributes and types](Loading-Networks-and-Attributes#wiki-Overview-attributes-and-types)
* [Import attributes from your file](Loading-Networks-and-Attributes#wiki-import-attributes-from-your-file)
* [Import attributes from databases](Loading-Networks-and-Attributes#wiki-import-attributes-from-databases)
* [Create your own attributes](Loading-Networks-and-Attributes#wiki-create-your-own-attributes) 

***

### Overview attributes and types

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
***

* [Attributes and types](Loading-and-editing-attributes#wiki-Attributes-and-types)
* [Import attributes from your file](Loading-and-editing-attributes#wiki-import-attributes-from-your-file)
* [Import attributes from databases](Loading-and-editing-attributes#wiki-import-attributes-from-databases)
* [Create your own attributes](Loading-and-editing-attributes#wiki-create-your-own-attributes) 
* [Edit your attributes](Loading-and-editing-attributes#wiki-edit-your-attributes) 
* [Delete attributes](Loading-and-editing-attributes#wiki-delete-attributes) 

***

## Attributes and types

###### What are the attributes?

Attributes are information relative to the elements of the network: nodes and edges. For example, if your nodes represents the proteins in a cell, then an **attribute** can be the "cellular location". Each node (protein) would have a different **attribute value** (nucleus, cytoplasm, membrane, etc) for the attribute "cellular location".

###### Attribute types: simple or lists?

When there is only one attribute value per node, then the attribute is simple (or a **string**). But there are cases when the information you want to integrate onto your network elements is not simple but complex. For example, imagine you want to represent the location of a protein. A protein can move among the different cellular organelles and be preset in several places. For example, the *Nuclear RNA export factor 1* protein, involved in the nuclear export of mRNA from the nucleus to the cytoplasm, will be present at both places. In these cases, the attribute is not a simple element but a **list** of elements.

***

## Import attributes from your file

Upload your own attributes by going to **File** > **Import** > **Node / edges attributes**. A window will appear. Browse your file and click OK. Your file must be a **flat text file**, and the different attributes must be separated by a tab. Note that **the first column must contain the name** of the element that will be use to map the attributes.

A preview of your data will appear in the window like a spreadsheet. Select the columns you want to import as attributes. You can change the attribute names by editing the corresponding column header. Finally, you can also allow CellMaps to create new nodes for unrecognized names. 

![importnodeattributes](../wiki/images/importnodeattributes.png)

***

## Import attributes from databases

Import attributes from a bunch of databases through [CellBase](http://docs.bioinfo.cipf.es/projects/cellbase) by going to **Attributes** > **Import Attributes from CellBase**. 

![importattributescellbase](../wiki/images/importattributescellbase.png)


***

## Create your own attributes 

You can create attributes directly on CellMaps by going to **Attributes** > **Edit Node/Edge**. An editor window will appear. To create an attribute, go to **add attribute** and expand the panel. First, write the name of the attribute, second select the attribute type and, finally, assign a default value. To save the attribute click on the apply button. 

![createattributes](../wiki/images/createattributes.png)



***

## Edit your attributes 

You can edit your attributes directly on CellMaps by going to **Attributes** > **Edit Node/Edge**. An editor window will appear. To modify attributes, go to **Edit** section. First, select the attribute name from the pull-down menu and, secondly, select the rows (nodes or edges) that you want to modify. NOTE that only the values for the **selected nodes** will be modified. To apply the change to all the elements just click on "select all" button.  Finally, introduce the new attribute value and click the blue button. 

Alternatively, you can **modify directly the editable spreadsheet** by double click on the spreadsheet cell and re-write the content. Changes will be automatically saved. 


![createattributes](../wiki/images/createattributes.png)



***

## Delete attributes 

To remove an attribute, go to **Attributes** > **Edit Node/Edge**. Here in the **delete attribute** select the attribute name from the list and click on the apply button. 





***

## Continue your analysis

Once your network and attributes are loaded, you can continue your analysis by setting the visual style of you network (see [[Network and attributes visualization]]) and performing analysis onto it (see [[Analysis]]).
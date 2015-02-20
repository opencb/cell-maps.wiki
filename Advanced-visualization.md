***

* [Overview: attribute types](Advanced-visualization#wiki-Overview-attribute-types)
* [Adding attribute data](Advanced-visualization#wiki-Adding-attribute-data)
* [Creating pie and donut charts](Advanced-visualization#wiki-Creating-pie-and-donut-charts)



***

##Overview attribute types

###### What are the attributes?

Attributes are information relative to the elements of the network: nodes and edges. For example, if your nodes represents the proteins in a cell, then an **attribute** can be the "cellular location". Each node (protein) would have a different **attribute value** (nucleus, cytoplasm, membrane, etc) for the attribute "cellular location".

###### Attribute types: simple or lists?

When there is only one attribute value per node, then the attribute is simple (or a **string**). But there are cases when the information you want to integrate onto your network elements is not simple but complex. For example, imagine you want to represent the location of a protein. A protein can move among the different cellular organelles and be preset in several places. For example, the *Nuclear RNA export factor 1* protein, involved in the nuclear export of mRNA from the nucleus to the cytoplasm, will be present at both places. In these cases, the attribute is not a simple element but a **list** of elements.

***

##Adding attribute data

There are several. 




***
##Creating pie and donut charts

###### When display nodes as pie charts?

You can display nodes as pie charts as long as the proper node attribute exist. 
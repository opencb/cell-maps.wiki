***
* [When display nodes as pie charts?](Advanced-visualization#wiki-When-display-nodes-as-pie-charts-?)
* [Creating pie and donut charts](Advanced-visualization#wiki-Creating-pie-and-donut-charts)



***




## When display nodes as pie charts?

You can display nodes as pie charts as long as the proper node attribute exist, that is, an attribute if type list, where the list elements separated by ´,´.

An example can be the case when you want to represent the expression of a protein in 3 conditions. In these cases, the attribute is not simple but a **list** of values (concretely 3 values, one per condition). See the following files to have an example:
  * [example: Network](../wiki/examples/network_with_attributes.sif) Small network of human proteins.
  * [example: Node attributes](../wiki/examples/attributes.txt) Table with attributes relative to the proteins (nodes). The first column contains the protein identifier, the second the cellular location (as single string) and the third the gene expression measured at three times (as list of numbers separated by ','). 

To learn more about how to create attributes and the types go to [Attributes and types](Loading-and-editing-attributes#wiki-Attributes-and-types) section.

***

##Creating pie and donut charts

Once you have the attribute in the correct format, go to the [Visualization settings box](Network-and-attributes-visualization#wiki-visualization-settings-box) and chose the visual parameter to configure and attribute. The visual parameters that work with lists are color, size and area for the pie charts and stroke color, stroke size and stroke area for the donut charts.




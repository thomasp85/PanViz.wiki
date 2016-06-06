The rightmost area is dedicated to legends and lookup information. At its most basic it shows the exact size of the different pangenome groups as well as the total number of gene groups in the current pangenome, along with a legend linking the colour of the gene ontology scale to actual term descriptions.

![Legends](https://dl.dropboxusercontent.com/u/2323585/panviz/legends.png)

The notable exception is the control right below the PanViz logo, which lets the user control the threshold used to define core groups. Usually the threshold is set to 1, meaning that a gene group must be present in all genomes in the pangenome to be defined as a core gene group. Sometimes a looser threshold is used to allow for missed genes during sequencing and annotation. This can be controlled by the slider where the threshold can be specified as a value between 0.5 and 1. Once a new value is chosen the visualisation will update accordingly, moving gene groups between the core and accessory bins.

In addition to the information discussed above, additional information related to specific parts of the visualisation will be presented below the legends when hovering over certain visual elements. 

![Hover info](https://dl.dropboxusercontent.com/u/2323585/panviz/hoverinfo.png)

Above we see the result of hovering over an arc representing the *metabolic process* gene ontology term. The user will get a short description of what the term cover as well as how this term is distributed between the pangenomic groups, both in raw numbers and normalised to the size of the pangenomic group. Similar information is presented when hovering over a pangenomic group arc.
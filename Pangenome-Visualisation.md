The center area is concerned with the main visualisation of the pangenome. This part has three different states, the current state being determined by what has been selected.

### Gene group flux state
![Circular view](https://dl.dropboxusercontent.com/u/2323585/panviz/circle.png)

This state is the state visible when the visualisation is opened. To get back to this state from the genome comparison state the user needs to deselect all genomes. To get back to this state from the gene ontology navigation state the user needs to zoom out from the top-most gene ontology term.

This state is intended to both show the relative size of the different pangenomic groups, the distribution of functionalities between the different pangenomic groups as well as showing the flux of gene groups as the pangenome is changed. The outermost arcs show the three different pangenomic groups, scaled by the number of gene groups they contain in the current pangenome. The inner arcs show the distribution of second-level biological process gene ontology terms within each group. In order to compare the sizes of a specific term across pangenomic groups the user can hover over the arc representing the term to get a direct comparison below the legends to the right. When the user changes the current pangenome by either changing the [core threshold](https://github.com/thomasp85/PanViz/wiki/Information-Look-Up), or [selecting a different group of genomes](https://github.com/thomasp85/PanViz/wiki/Pangenome-Navigation#selecting-pangenome-subsets) the flux of gene groups is shown by animating removing, addition and the transition to new pangenomic groups. After the animation has ended it is possible to query the flux of a single gene ontology term by hovering over it. This will create arcs that show the latest change to the term using chords. Red chords show gene groups that have been removed from the term and green chords show gene groups that has been added. Furthermore a numeric summation of the changes is shown in the legend area.

### Genome comparison state
![Barstack view](https://dl.dropboxusercontent.com/u/2323585/panviz/barstack.png)

This state show how one or two genomes are represented by the current pangenome. To get to this state from any of the other two states, [select a genome](https://github.com/thomasp85/PanViz/wiki/Pangenome-Navigation#selecting-genomes).

The purpose of this state is to show how genomes are represented by a pangenome. This is achieved by showing the pangenome as a central stacked bar chart and genomes as stacked bars on either side, with thick diagonals where the gene groups in each of the genomes is located in the pangenome. If two genomes are selected each diagonal will receive an additional shading showing the proportion of gene groups that is shared by the two genomes in addition to the pangenome. Updating of the pangenome is also possible in this state but the flux will not be visible as the bars simply update to reflect the new pangenome.

### Gene ontology navigation state
![Treemap view](https://dl.dropboxusercontent.com/u/2323585/panviz/treemap.png)

This state allows the user to investigate the hierarchical nature of the gene ontology as it is represented by the pangenome. To get to this state from either of the other two states click on a bar/arc representing a gene ontology term for the pangenome.

The topmost terms of the gene ontology are very broad, so the different levels shown in the two states above might not be specific enough for the user. To help with this PanViz provides a navigation into the sub terms of the gene ontology through a treemap. The rectangles in the treemap is scaled to reflect the number of gene groups contained by the term and it is possible to zoom into a term by clicking on the respective rectangle. A description of the term is available to the right, along with the number of gene groups represented. In order to zoom out to the parent term, click on the blue header bar above the treemap. Note that because the gene ontology is not a tree structure but a directed acyclic graph, the treemap is an approximation. The size of the rectangles can only be compared against other terms with the same parent and while this should generally not pose any interpretational problems it should be kept in mind.

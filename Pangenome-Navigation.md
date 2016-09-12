The left area of a PanViz visualisation is concerned with overview of the included genomes, allowing for selection of single genomes, and defining pangenome subsets. The area contains two subviews each representing the relationship between the included genomes in a different way, either as a scatterplot or a dendrogram

### The Scatter Plot
![Scatter plot](https://dl.dropboxusercontent.com/u/2323585/panviz/scatter.png)

The scatterplot shows the presence/absence matrix by reducing the number of dimensions in the data set, either by multidimensional scaling (MDS) or principal component analysis (PCA). The user is free to switch between the two projections, but the nature of how they are calculated (choice of distance measure etc.) is decided on creation time and cannot be changed through the visualisation.

### The Dendrogram
![Dendrogram](https://dl.dropboxusercontent.com/u/2323585/panviz/dendrogram.png)

The dendrogram shows the relationship between the genomes in the visualisation through a hierarchical clustering based on the presence/absence matrix. The choice of distance measure and clustering method is decided on creation time and cannot be changes through the visualisation. As dendrograms can easily grow to huge sizes of each leaf are to be easily discernible, the dendrogram view offers a zoom functionality. At the onset the dendrogram is zoomed out and leaf labels are hidden. Hovering over leafs will show the label for the respective label, as will other behaviour that highlights specific genomes. Using the toggle in the upper left corner it is possible to zoom into a specific area, by first selecting the *"+"* button and then clicking on the area to zoom into. Once transitioned into the zoomed-in state, all leaf labels are drawn and the user can drag up and down to reveal different areas of the dendrogram.

The dendrogram and scatter plot is linked so that hovering over a genome in either plot will highlight the genome in both plots - if the dendrogram is zoomed out, the leaf label will appear once the user hovers over the respective genome in the scatter plot.

### Selecting Pangenome Subsets
When a PanViz visualisation is opened the full pangenome is visible by default. One of the powers of PanViz is that it allows for dynamic redefinition of the pangenome through definition of pangenome subsets. This is done through the dendrogram by selecting a branch of the pangenome containing the subset of genomes of interest. Once selected a blue rectangle will highlight the selection and the rest rest of the visualisation will update to reflect the new pangenome.

### Selecting Genomes
Besides selecting subsets of the main pangenome it is also possible to select single genomes be clicking on a point in the scatter plot or a leaf in the dendrogram. Selecting a genome will change  the visualisation to the genome comparison state. Up to two genomes can be selected at a time and a selected genome can be deselected by clicking on it again. If two genomes are selected and it is needed to select a new genome, first deselect the genome that should be removed, then select the new one. Once no genomes are selected the visualisation transition backs to the default gene group flux state.
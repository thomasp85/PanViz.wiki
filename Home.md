## PanViz Tutorial
These pages describe how to interpret and navigate PanViz visualisations. For guidance on how to create new PanViz visualisations readers are directed towards the [PanVizGenerator](https://github.com/thomasp85/PanVizGenerator) package and its accompanying vignette. PanVizGenerator is part of [Bioconductor](https://www.bioconductor.org/packages/PanVizGenerator/).

This wiki is accessed when clicking on the question mark in the lower right corner of a PanViz visualisation. For the readers that have arrived here by other means, and do not have a PanViz visualisation at hand, one can be accessed at this repository's [webpage](http://thomasp85.github.io/PanViz) (For those on a cellular connection it should be noted that the webpage downloads ~20Mb of data).

### Overview
PanViz is an interactive HTML-based visualisation of the structure of functionally annotated [pangenomes](https://en.wikipedia.org/wiki/Pan-genome), written using [d3.js](https://d3js.org). The visualisation is not tied to any particular gene clustering tool, though [FindMyFriends](https://github.com/thomasp85/FindMyFriends) is particularly well integrated, as it is written by the same person.

The purpose of the visualisation is to allow researchers to investigate how gene functionality is distributed within a pangenome and how the distribution might change as different subsets of the pangenome is selected. The visualisation is divided into four main areas:

![Overview of PanViz](https://dl.dropboxusercontent.com/u/2323585/panviz/overview.png)

#### 1. Pangenome and genome selection
The purpose of this part is to allow for selection of subsets of genomes in order to define new pangenomes, as well as selecting single genomes to compare to the current pangenome. [Read more...](https://github.com/thomasp85/PanViz/wiki/Pangenome-Navigation)

#### 2. Pangenome visualisation
This area is devoted to the main visualisation. Depending on the state of the visualisation, one of three different visualisations will be present here, either the default circular view, a stacked bar-chart view or a treemap view. [Read more...](https://github.com/thomasp85/PanViz/wiki/Pangenome-Visualisation)

#### 3. Gene group overview and selection
This part shows a table with all currently selected gene groups along with their classification within the current pangenome. On top a selection of icons specify different means of changing or refining the current selection. [Read more...](https://github.com/thomasp85/PanViz/wiki/Gene-Group-Selection)

#### 4. Legends and lookup information
In the last area different information related to the pangenome, as well as the parts currently below the mouse point, is presented. [Read more...](https://github.com/thomasp85/PanViz/wiki/Information-Look-Up)
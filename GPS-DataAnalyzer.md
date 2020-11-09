# Welcome to the GPS DataAnalyzer wiki!

### Introduction
GPS DataAnalyzer is a software built to make your Geographic Information System work pretty easy.
It is built using pyQt and tKinter. Users can display maps using excel files containing GPS coordinates or even with a drag-drop.

### Features and Bindings
**Import shapefile** - User can choose a shapefile and draw a map piece.
**Switch projection** - switches between Mercator and Azimuthal projections.

The scroll wheel or finger touchpad gestures can be used to zoom in and out.
Left(primary) click will print geo-location i.e. coordinates of the selected point on the map.
The nodes can be added, moved, resized, and deleted on/from the map.
Additionally, the whole map can be deleted whenever required.
**Golf** implements _import and drawing of shapefiles_ and _zoom system_.

For directions on how to install and run, please head over [here](https://github.com/kartik1000/CS308-GPS-DataAnalyzer/wiki/Installation)

### How to use GPS DataAnalyzer?

![Application Screenshot](https://github.com/kartik1000/CS308-Assignment-4/blob/main/wiki/ss1.jpeg)

* The _Import Nodes_ button opens up an explorer/finder dialogue box to select a shapefile/xls file and adds a pointer on the map corresponding to the location selected.
* The _Analyze_ button is a WIP for release v1.0. It is expected to deliver all the statistical information, GPS DataAnalyzer is designed for.
* The two fields below _Analyze_ button are there for the user to enter a _start_ and an _end_ date - the time period for which the data is required.
* The _Delete Map_ button will delete the entire map, in case required.
* The _Delete Selected Nodes_ button, intuitively, deletes the selected nodes.

Play along with GPS DataAnalyzer and report any issues/feature requests/bugs in the issue tracker.
We welcome other contributors to the project ;).
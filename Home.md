# Welcome to the EZ-GIS wiki!

### Introduction
EZ-GIS is a software built to make your Geographic Information System work pretty easy.
It is built using pyQt and tKinter. Users can display maps using excel files containing GPS coordinates or even with a drag-drop.

### Features and Bindings
**Import shapefile** - User can choose a shapefile and draw a map piece.
**Switch projection** - switches between Mercator and Azimuthal projections.

The scroll wheel or finger touchpad gestures can be used to zoom in and out.
Left(primary) click will print geo-location i.e. coordinates of the selected point on the map.
The nodes can be added, moved, resized, and deleted on/from the map.
Additionally, the whole map can be deleted whenever required.
**Golf** implements _import and drawing of shapefiles_ and _zoom system_.

### How to use?

EZ-GIS needs three Python libraries:

* `pyshp` to read shapefiles.
* `shapely` to convert a multi-polygon into a set of polygons.
* `pyproj` to translate geo-coordinates (longitude and latitude) into projected coordinates.

So in order to be able to use EZ-GIS, do this on your command line:

```bash
pip install pyshp
pip install shapely
pip install pyproj
```

Now pyQt5 is also required. pyQt4 and less is not tested.
Download pyQt5 from [ehre](https://www.riverbankcomputing.com/software/pyqt/download5)

For the tkinter version - the GUI - Pillow (ImageTk) is required: it can be installed directly via pip.

```
sudo apt-get install python3-tk (linux)
sudo apt-get install python3-pil.imagetk (linux)
pip install pillow (windows & macOS)
```
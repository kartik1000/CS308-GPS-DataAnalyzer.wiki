# How to install and run?

GPS DataAnalyzer is mainly built on Tkinter and apart from that it needs three Python libraries:

* `pyshp` to read shapefiles.
* `shapely` to convert a multi-polygon into a set of polygons.
* `pyproj` to translate geo-coordinates (longitude and latitude) into projected coordinates.

So in order to be able to use GPS DataAnalyzer, do this on your command line:

```bash
pip install pyshp
pip install shapely
pip install pyproj
```

Now, pyQt5 is also required. pyQt4 and less are not tested.
Download pyQt5 from [here](https://www.riverbankcomputing.com/software/pyqt/download5)

For the tkinter version - the GUI - Pillow (ImageTk) is required: it can be installed directly via pip.

```
sudo apt-get install python3-tk (linux)
sudo apt-get install python3-pil.imagetk (linux)
pip install pillow (windows & macOS)
```

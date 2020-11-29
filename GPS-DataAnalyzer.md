# Welcome to the GPS DataAnalyzer wiki!

### Introduction
GPS DataAnalyzer is a software built to make your Geographic Information System work pretty easy.
It is built using pyQt and tKinter. Users can display maps using excel files containing GPS coordinates or even with a drag-drop.

### Features and Bindings
**Import shapefile** - User can choose a shapefile and draw a map piece. </br>
**Switch projection** - switches between Mercator and Azimuthal projections </br>
**Weather Analysis** - Get Detailed Weather analysis for your last marked coordinates </br>
**LandSat Exploration** - Get all the scenes for your last marked coordinate and from your start and end date. It also shows the plot between cloud cover and different scenes datestamp. It also gives you the option to download Landsat data from a specific scene</br>
The scroll wheel or finger touchpad gestures can be used to zoom in and out.
Left(primary) click will print geo-location i.e. coordinates of the selected point on the map.
The nodes can be added, moved, resized, and deleted on/from the map.
Additionally, the whole map can be deleted whenever required.

For directions on how to install and run, please head over [here](https://github.com/kartik1000/CS308-GPS-DataAnalyzer/wiki/Installation)

### How to use GPS DataAnalyzer?

* The _Import Way points_ button opens up an explorer/finder dialogue box to select a shapefile/xls file and adds a pointer on the map corresponding to the location selected.
* The Weather_analysis_ button is used to give you detailed information on the weather of your last marked coordinate. Ranging from Timezone to Pressure, Humidity, and many other fields.
* The Landsat_exploration_ button tells the number of scenes at the last selected coordinate from the given start and end date. It also tells us the variation of cloud cover in that region and also gives one to download detailed Landsat data from a given scene. 
* The two fields below the Weather_Analysis_ button are there for the user to enter a _start_ and an _end_ date - the time period for which the data is required.
* The _Delete Map_ button will delete the entire map, in case required.
* The _Delete Selected Way nodes_ button, intuitively, deletes the selected nodes.

### Features

* Weather Analysis - Just put a waypoint on the map and hit the button "Weather Analysis". The OpenWeatherMap API returns a wide range of features related to the selected location. The displayed features include temperature, pressure, wind speed and direction, visibility and many more.

* LanSat Analysis - Select a waypoint and enter a time range in the from and to entries. The LandSat Analysis buttons displays a bar plot of the cloud cover fraction of the selected region for easy visualization of the data. You can also download the relevant LandSat data by clicking the Download button. 

Play along with GPS DataAnalyzer and report any issues/feature requests/bugs in the issue tracker.
We welcome other contributors to the project ;)

![](https://github.com/kartik1000/CS308-Assignment-4/blob/main/wiki/interface1.png)
![](https://github.com/kartik1000/CS308-Assignment-4/blob/main/wiki/interface2.png)
![](https://github.com/kartik1000/CS308-Assignment-4/blob/main/wiki/interface3.png)
![](https://github.com/kartik1000/CS308-Assignment-4/blob/main/wiki/interface4.png)

_**this page is really under construction!**_

# Welcome to the IOGeopaparazzi wiki!
The aim of this plug in is to provide a simplified interface to manage geospatial information from/to [Geopaparazzi](http://geopaparazzi.github.io/geopaparazzi/).

At this stage, the plugin is experimental and use it at your own risk!

The IO Geopaparazzi plug-in shares some new functions to operate with Geopaparazzi, in particular to “read” the gpap file (the file where Geopaparazzi saves all the recorded data, e.g. notes, forms, tracks, images and bookmarks) and prepare the base maps to be loaded as background in the Geopaparazzi project.

The IO Geopaparazzi plug-in adds three geoalgorithms to the processing framework under the “IO Geopaparazzi” group.
## gpap to vector layers
The geoalgorithm requires two parameters. One is the path to the gpap file and the second is the path where will be created the “images” and the “thumbnails” folders.
Images and thumbnails included in the gpap file, will be saved under the “images” and the “thumbnails” folders respectively.

All the vector layers (the image positions, the notes and the forms, the tracks and the bookmarks) are loaded in the QGIS project as temporary files.
### Import a gpap file
![gpap to layers in QGIS](https://github.com/eachiaradia/IOGeopaparazzi/blob/master/wiki/gpap2layer.gif)
### Open an image (and rotate it if necessary) 
![gpap to layers in QGIS](https://github.com/eachiaradia/IOGeopaparazzi/blob/master/wiki/openimage.gif)

## vector layers to sqlite
The geoalgorithm exports all the selected vector layers loaded in the QGIS project in a single spatialite database (SQLITE). The required parameters are the list of vector layers to be exported and the name of the new spatialite file that will be saved.

To load the spatialite database in the Geopaparazzi project please refer to this [instructions](http://geopaparazzi.github.io/geopaparazzi/maps.html#overlay-maps).
## canvans layers to MBTiles
The geoalgorithm exports all the selected layers loaded in the QGIS project in a single tiles database ([MBTILES](https://github.com/mapbox/mbtiles-spec)). The required parameters are: the extend to the map to be exported, the minimum and the maximum scale factor to be used (see [details](http://wiki.openstreetmap.org/wiki/Zoom_levels)), the tile dimension and the admissible maximum number of tiles.
To load the MBTILES file in the Geopaparazzi project please refer to this [instructions](http://geopaparazzi.github.io/geopaparazzi/main_view_menu.html#select-tile-source).
## Known issues
### gpap to vector layers
Temporary files must be saved on the harddisk before closing the QGIS project. To maintain the functionality of the layers (open image, popup, etc.), save also the layer styles (properties --> save style --> save as qml with the same name of the layer).

If you change the path to the images and thunbnails folder, you have also to modify the action associated to the image positions layers.

Images are not automatically rotated after creation. You can manually rotate images after creation using the “open image” action. Both the image and the thumbnail is automatically updated.

### vector layers to sqlite
Some attributes tables can induce errors when generating the spatialite database. Please consider to reduce the number of attributes to the minimum strictly necessary and avoid “special” characters.

Input memory layers are not supported at the moment. I’m working to manage this issues better.
### canvans layers to MBTiles
The process required a lot of time to create large number of tiles. Be patient!

At the moment, labels are exported but overlapping can be present
## Credits
The gpap to vector layers derives from the [Export Geopaparazzi](https://plugins.qgis.org/plugins/ExportGeopaparazzi/) plugin.

The vector layers to sqlite is slightly inspired to the [Qspatialite](https://plugins.qgis.org/plugins/QspatiaLite/) plugin.

The canvans layers to MBTiles use the same core function of the [qtiles](https://plugins.qgis.org/plugins/qtiles/) plugin.

Rotation icons are modified from [dannya](https://openclipart.org/detail/198400/mono-rotate-left).

Save file icon is from [tsaoja](https://openclipart.org/detail/237989/save-file).

Arrow from [mystica](https://openclipart.org/detail/15193/arrow-set-comic).

Geopaparazzi logo from its [wiki](http://geopaparazzi.github.io/geopaparazzi/index.html#).


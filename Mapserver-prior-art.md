Collected here: anything clever done to create WMS on the fly in Mapwarper.  

### [Using Ruby+MapScript to generate a fresh layer to preview a referenced image](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/controllers/maps_controller.rb#L714)

This bit of code reads in a [template Mapserver mapfile](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/lib/mapserver/wms.map) and adds a new layer to it from the target image with some pre-canned characteristics.  

Mapwarper also has the concept of a layer which is basically an OTF mosaic of many related maps (I think). You can see the use of MapScript in the layer case [here](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/controllers/layers_controller.rb#L462). 
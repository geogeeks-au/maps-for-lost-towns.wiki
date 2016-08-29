Collected here: shelling out to GDAL command line tools from Mapwarper. Links lead to Mapwarper code references. 

[Translate an uploaded file to a standard TIFF](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L134)

    $GDAL_PATH/gdal_translate $INPUTFILE -outsize $DEST_WIDTH $DESTHEIGHT \ 
    -co COMPRESS=DEFLATE -co PHOTOMETRIC=RGB -co PROFILE=BASELINE $OUTPUT_TIF

[Add TIFF overviews to a generated TIFF (makes retrieval at large map scales faster)]
(https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L140)
    
    $GDAL_PATH/gdaladdo -r average $INPUT_TIF 2 4 8 16 32 64

[Create a tile index shapefile from a directory containing a bunch of warped rasters] 
(https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L134)

    $GDAL_PATH/gdaltindex -write_absolute_path $OUTPUT_INDEX_SHAPEFILE $INPUT_FOLDER/*.$EXT

[Get a raster mask file from an uploaded vector file] 
(https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L535) [GDAL API reference](http://www.gdal.org/gdal_rasterize.html)

    $GDAL_PATH/gdal_rasterize -i  -burn 17 -b 1 -b 2 -b 3 \ 
    $VECTOR_FILE -l $NAME_OF_VECTOR_FILE_LAYER $TARGET_TIF

Think this mask file gets used in the subsequent Mapserver config? To be confirmed. The value 17 is the NODATA value that Mapwarper has cheekily decided to use for its masking (see masking options on warp later). Could probably do this with true alpha / opacity band support by using JPEG 2000 (or maybe even using GeoTIFF properly). 

[Get a previously warped TIFF's geographical bounding box] 
(https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L379)

Bit of a hack here. Mapwarper runs gdalinfo and then parses corner point data from stderr. 

    $GDAL_PATH/gdalinfo $INPUT_WARPED_TIF
    $DO_STUFF_TO_PARSE "Lower Left" "Upper Right" 
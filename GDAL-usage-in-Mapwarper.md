Collected here: shelling out to GDAL command line tools from Mapwarper. Links lead to Mapwarper code references. 

### [Translate an uploaded file to a standard TIFF](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L134)

    $GDAL_PATH/gdal_translate $INPUTFILE -outsize $DEST_WIDTH $DESTHEIGHT \ 
    -co COMPRESS=DEFLATE -co PHOTOMETRIC=RGB -co PROFILE=BASELINE $OUTPUT_TIF

### [Add TIFF overviews to a generated TIFF](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L140)

TIFF overviews make retrieval of image views at large map scales much faster. GeoTIFF is a slow and crappy format made glorious by its ubiquity, interoperability, high quality implementation and non-shit metadata header. 

    $GDAL_PATH/gdaladdo -r average $INPUT_TIF 2 4 8 16 32 64

### [Create a tile index shapefile from a directory containing a bunch of warped rasters](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L134)

    $GDAL_PATH/gdaltindex -write_absolute_path $OUTPUT_INDEX_SHAPEFILE $INPUT_FOLDER/*.$EXT

### [Get a raster mask file from an uploaded vector file](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L535) 
[GDAL API reference](http://www.gdal.org/gdal_rasterize.html)

    $GDAL_PATH/gdal_rasterize -i  -burn 17 -b 1 -b 2 -b 3 \ 
    $VECTOR_FILE -l $NAME_OF_VECTOR_FILE_LAYER $TARGET_TIF

An excellently hinky GDAL command. This mask gets used in the subsequently created VRT prior to final warping. The value 17 is the NODATA value that Mapwarper has cheekily decided to use for its masking. Could probably do this with true alpha / opacity band support by using JPEG 2000 (or maybe even using GeoTIFF properly). 

### [Create a VRT from an input TIFF, masking and user-submitted GCPs](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L597)

    $GDAL_PATH/gdal_translate -a_srs '+init=epsg:4326' -of VRT \ 
    $CONVERTED_TIF $VIRTUAL_WARPED.vrt $MAGIC_GCP_STRING

The $MAGIC_GCP_STRING value is generated using Ruby helper functions on the GCP class. A GCP (Ground Control Point) relates a pixel location in an image (x,y) to a known geographical location (long, lat) or (easting, northing)—in Mapwarper they're all geodetic. The format GDAL uses is via the -gcp command line option: 

    -gcp $X, $Y, $LONG, $LAT

Several such options can be present, the $MAGIC_GCP_STRING consists of one for each GCP registered by the Mapwarper user for the uploaded map image. Here's the [bit of code](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/gcp.rb#L18).

### [Create the real warped output file with gdalwarp](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L617)

    $GDAL_PATH/gdalwarp $MEMORY_LIMIT $TRANSFORM_OPTION $RESAMPLE_OPTION \ 
    -dstalpha $MASK_OPTIONS -s_srs 'EPSG:4326' $VIRTUAL_WARPED.vrt \ 
    $REAL_WARPED_TIF -co TILED=YES -co COMPRESS=LZW

Take the VRT that was created from the GCPs, the mask options and the source image and read the virtual pixels off into a compressed TIFF.

* MASK_OPTIONS: This is -srcnodata '17 17 17' if you're using a NODATA value
* MEMORY_LIMIT: This is an optional numerical value -wm BIGNUM 
* TRANSFORM_OPTION, RESAMPLE_OPTION: not yet sure what's being done here

### [Get a previously warped TIFF's geographical bounding box](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L379)

Bit of a hack here. Mapwarper runs gdalinfo and then parses corner point data from stderr. 

    $GDAL_PATH/gdalinfo $INPUT_WARPED_TIF
    $DO_STUFF_TO_PARSE "Lower Left" "Upper Right" 

Note a [less hacky method](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/lib/misc/gdalinfo.rb#L3) used elsewhere (call into the underlying info API via GDAL Ruby bindings). 


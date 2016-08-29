Collected here: shelling out to GDAL command line tools from Mapwarper. Links lead to Mapwarper code references. 

### GDAL usage

[Translate an uploaded file to a standard TIFF](https://github.com/timwaters/mapwarper/blob/2b896f13dd4270c6531b533eb2dd506f93d86b98/app/models/map.rb#L134)

    $GDAL_PATH/gdal_translate $INPUTFILE -outsize $DEST_WIDTH $DESTHEIGHT \ 
    -co COMPRESS=DEFLATE -co PHOTOMETRIC=RGB -co PROFILE=BASELINE $OUTPUT_TIF
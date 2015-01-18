GIS Analysis and GDAL
=====================
type: draft
NOT posted: 2013-01-01

Text.

Raster vs. Vector: http://www.csc.noaa.gov/digitalcoast/geozone/raster-vs-vector

Bounds and GIS utilities: 

http://metajungle.github.io/leaflet-draw-bounds/
https://github.com/metajungle/gis-utils

Nice slides: 

ftp://ftp.remotesensing.org/gdal/presentations/OpenSource_Weds_Andre_CUGOS.pdf


    gdal_translate -co COMPRESS=LZW -co PREDICTOR=3 -co TFW=YES -of GTiff -projwin -75.0914967 38.451304 -75.0492288 38.324385 imgn39w076_13.img oc-new.tif

    gdaldem color-relief oc-new.tif scale.txt test.tif

scale.txt
    
    10     240 250 150
    0      0   0   0

Convert to JPEG:

    gdal_translate -of JPEG -scale -co worldfile=yes input.tiff output.jpg


Integrate TIFF with World File into GeoTIFF

    geotifcp -e oc-high-res.tfw oc-high-res.tif new.tif

Convert Shapefile to GeoJSON

    ogr2ogr -f GeoJSON -t_srs crs:84 [name].geojson [name].shp

http://ben.balter.com/2013/06/26/how-to-convert-shapefiles-to-geojson-for-use-on-github/ 

http://geojsonlint.com/ 

Cut by Shapefile: 

    gdalwarp -cutline INPUT.shp -crop_to_cutline -dstalpha INPUT.tif OUTPUT.tif


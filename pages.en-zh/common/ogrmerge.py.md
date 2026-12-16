# ogrmerge.py

## English introduction

> Merge several vector datasets into a single one.
> More information: <https://gdal.org/programs/ogrmerge.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a GeoPackage with a layer for each input Shapefile:

`ogrmerge.py -f {{GPKG}} -o {{path/to/output.gpkg}} {{path/to/input1.shp path/to/input2.shp ...}}`

- EN (no matching Chinese example): Create a virtual datasource (VRT) with a layer for each input GeoJSON:

`ogrmerge.py -f {{VRT}} -o {{path/to/output.vrt}} {{path/to/input1.geojson path/to/input2.geojson ...}}`

- EN (no matching Chinese example): Concatenate two vector datasets and store source name of dataset in attribute 'source_name':

`ogrmerge.py -single -f {{GeoJSON}} -o {{path/to/output.geojson}} -src_layer_field_name country {{source_name}} {{path/to/input1.shp path/to/input2.shp ...}}`

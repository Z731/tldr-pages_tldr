# gdalwarp

## English introduction

> Image reprojection and warping utility.
> More information: <https://gdal.org/programs/gdalwarp>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Reproject a raster dataset:

`gdalwarp -t_srs {{EPSG:4326}} {{path/to/input.tif}} {{path/to/output.tif}}`

- EN (no matching Chinese example): Crop a raster dataset by using specific coordinates:

`gdalwarp -te {{min_x}} {{min_y}} {{max_x}} {{max_y}} -te_srs {{EPSG:4326}} {{path/to/input.tif}} {{path/to/output.tif}}`

- EN (no matching Chinese example): Crop a raster dataset using a vector layer:

`gdalwarp -cutline {{path/to/area_to_cut.geojson}} -crop_to_cutline {{path/to/input.tif}} {{path/to/output.tif}}`

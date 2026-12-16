# ogrinfo

## English introduction

> List information about an OGR-supported data source.
> More information: <https://gdal.org/programs/ogrinfo.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List supported formats:

`ogrinfo --formats`

- EN (no matching Chinese example): List layers of a data source:

`ogrinfo {{path/to/input.gpkg}}`

- EN (no matching Chinese example): Get detailed information about a specific layer of a data source:

`ogrinfo {{path/to/input.gpkg}} {{layer_name}}`

- EN (no matching Chinese example): Show summary information about a specific layer of a data source:

`ogrinfo -so {{path/to/input.gpkg}} {{layer_name}}`

- EN (no matching Chinese example): Show summary of all layers of the data source:

`ogrinfo -so -al {{path/to/input.gpkg}}`

- EN (no matching Chinese example): Show detailed information of features matching a condition:

`ogrinfo -where '{{attribute_name > 42}}' {{path/to/input.gpkg}} {{layer_name}}`

- EN (no matching Chinese example): Update a layer in the data source with SQL:

`ogrinfo {{path/to/input.geojson}} -dialect SQLite -sql "{{UPDATE input SET attribute_name = 'foo'}}"`

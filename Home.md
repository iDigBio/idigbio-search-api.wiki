# Attribution block
Each request will also return a top level attribution block containing recordset information for recordsets covered by the request, potentially including counts.

# Summary Information
* Number of records with geopoints

# View
## Basic Access

```
GET /v2/view/:type/:uuid
```

Returns idigbio record format (legacy api), equivalent to the current legacy api.

# Search
## Basic searching

```
GET, POST /v2/search/
```
Parameter | Description
:-------------:|:--:
q | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
sort | field to sort on, pick from [Record Query Fields](Index-Fields#record-query-fields)
limit | max results
offset | skip results

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

# Media
## Searching for mediarecord objects

```
GET, POST /v2/media/
```

Parameter | Description
:-------------:|:--:
q | Search Query in [iDigBio Query Format](Query-Format), using [Media Query Fields](Index-Fields#media-query-fields)
rq | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
sort | field to sort on, pick from [Media Query Fields](Index-Fields#media-query-fields)
limit | max results
offset | skip results

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

# Mapping

## Bulk Points

```
GET, POST /v2/mapping/point
```

Parameter | Description
:-------------:|:--:
q | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
sort | field to sort on, pick from [Record Query Fields](Index-Fields#record-query-fields)
limit | max results
offset | skip results

Returns GeoJSON feature collection record points, with the record as the properties.

## Tiled Points

```
GET, POST /v2/mapping/point/:z/:x/:y
```
Parameter | Description
:-------------:|:--:
q | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
sort | Field to sort on, pick from [Record Query Fields](Index-Fields#record-query-fields)
limit | max results
offset | skip results

Returns GeoJSON feature collection record points, with the record as the properties. Points return are limited to the specific web-mapping tile that is called.

## Bulk Geohash

```
GET, POST /v2/mapping/geohash
```

Parameter | Description
:-------------:|:--:
q | Search query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
gh_facet | top level index term ([Record Query Fields](Index-Fields#record-query-fields)) to include in properties

Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property, and one or more top level index terms as sub-aggregates.

## Tiled Geohash

```
GET, POST /v2/mapping/geohash/:z/:x/:y
```
Parameter | Description
:-------------:|:--:
q | search query, [Record Query Fields](Index-Fields#record-query-fields)
gh_facet | top level index term ([Record Query Fields](Index-Fields#record-query-fields)) to include in properties

Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property, and one or more top level index terms as sub-aggregates. Bounding boxes return are limited to the specific web-mapping tile that is called.
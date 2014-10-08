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
q | search query, [Record Query Fields](Index-Fields#record-query-fields)
sort | field to sort on, [Record Query Fields](Index-Fields#record-query-fields)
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
q | search query, [Media Query Fields](Index-Fields#media-query-fields)
rq | search query, [Record Query Fields](Index-Fields#record-query-fields)
sort | field to sort on, [Media Query Fields](Index-Fields#media-query-fields)
limit | max results
offset | skip results

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

# Mapping

## Bulk geohash

```
GET, POST /v2/mapping/geohash
```

Parameter | Description
:-------------:|:--:
q | search query, [Record Query Fields](Index-Fields#record-query-fields)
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

## GeoJSON tile view.
Returns tile bounded subsets for mapping.

> GET /v2/mapping/<geohash|point><z>/<x>/<y>?q=<idigbio search shim>&gh_facet=<top level index term>&sort=<field to sort on>&limit=<max results>&offset=<skip results>
> POST /v2/mapping/<geohash|point><z>/<x>/<y>
> 	q = <idigbio search shim>
> gh_facet=<top level index term, only applies to geohash>
> sort = <field to sort on, only applies to points>
> 	limit = <max results, only applies to points>
> 	offset = <skip results, only applies to points>

### if type is point
Returns GeoJSON featurecollection record points, with the record as the properties

### if type is geohash
Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property, and one or more top level index terms as sub-aggregates.
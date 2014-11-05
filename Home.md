# iDigBio Search API
Below is the proposed functionality for an eventual iDigBio search API. It uses technology and patterns common in other parts of iDigBio to build a wrapper around the full elasticsearch API, exposing a minimal subset. The code in this repository implements all of the documented functionality, although it may not be bug free or optimal.

There are several things not covered here, such as this API's relation to the v1 Access API, and this API does not yet include all of the functionality necessary to completely replace the raw elastic search API for all portal and research use cases. In particular, it current provides no mechanisms for aggregations of any kind.

* [Attribution Block](#attribution-block)
* [View](#view)
 * [Basic Access](#basic-access)
* [Search](#search)
 * [Basic Search](#basic-searching)
* [Media](#media)
 * [Searching for Media Record objects](#searching-for-mediarecord-objects)
* [Mapping](#mapping)
 * [Create Map](#create-map)
 * [Tiled Points](#tiled-points)
 * [Bulk Geohash](#bulk-geohash)
 * [Tiled Geohash](#tiled-geohash)
 * [Tiled PNG](#tiled-png)
 * [Map Points](#map-points)

# Attribution block
Each request will also return a top level attribution block containing recordset information for recordsets covered by the request, potentially including counts.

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
rq | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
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
mq | Search Query in [iDigBio Query Format](Query-Format), using [Media Query Fields](Index-Fields#media-query-fields)
rq | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
sort | field to sort on, pick from [Media Query Fields](Index-Fields#media-query-fields)
limit | max results
offset | skip results

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

# Mapping

## Create Map

```
GET, POST /v2/mapping/
```

Parameter | Description
:-------------:|:--:
rq | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
style | Needs Description
type | Geohash or Point

Returns the map definition and attribution information. Also returns the map short code, and URLs to tile endpoints.

**For everything below this, the parameter :s is the map short code.**

## Tiled Points

```
GET, POST /v2/mapping/point/:z/:x/:y
```
Parameter | Description
:-------------:|:--:
rq | Search Query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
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
rq | Search query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)

Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property.

## Tiled Geohash

```
GET, POST /v2/mapping/geohash/:z/:x/:y
```
Parameter | Description
:-------------:|:--:
rq | Search query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)

Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property. Bounding boxes return are limited to the specific web-mapping tile that is called.

## Tiled PNG

```
GET, POST /v2/mapping/tile/:z/:x/:y.png
```
Parameter | Description
:-------------:|:--:
rq | Search query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)

Returns PNG map tiles

## Map Points

```
GET, POST /v2/mappoints/
```
Parameter | Description
:-------------:|:--:
lat | Latitude of the map click
lon | Longitude of the map click
zoom | current zoom level of the map
rq | Search query in [iDigBio Query Format](Query-Format), using [Record Query Fields](Index-Fields#record-query-fields)
sort | Field to sort on, pick from [Record Query Fields](Index-Fields#record-query-fields)
limit | max results
offset | skip results

Returns points "near" a click location on a map. Primarily useful for retrieving data for a map popup on click event. Returns a data format identical to basic searching.
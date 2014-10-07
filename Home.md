
Attribution block
View
Basic Access
Search
Basic searching
Media
Searching for mediarecord objects
Searching for mediarecord objects, by record
Mapping
Bulk requesting
GeoJSON tile view. Returns tile bounded subsets for mapping.
Attribution block
Each request will also return a top level attribution block containing recordset information for recordsets covered by the request, potentially including counts.

Summary Information
Number of records with geopoints
View
Basic Access

GET /v2/view/<type>/<uuid>

Returns idigbio record format (legacy api), equivalent to the current legacy api.
Search
Basic searching

GET /v2/search/?q=<idigbio search shim>&sort=<field to sort on>&limit=<max results>&offset=<skip results>
POST /v2/search/
	q = <idigbio search shim>
	sort = <field to sort on>
	limit = <max results>
	offset = <skip results>

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

Media
Searching for mediarecord objects

GET /v2/media/?q=<idigbio search shim>&sort=<field to sort on>&limit=<max results>&offset=<skip results>
POST /v2/media/
	q = <idigbio search shim, for mediarecords>
	sort = <field to sort on>
	limit = <max results>
	offset = <skip results>

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

Searching for mediarecord objects, by record

GET /v2/media/?rq=<idigbio search shim>&sort=<field to sort on>&limit=<max results>&offset=<skip results>
POST /v2/media/
	q = <idigbio search shim, for mediarecords>
	rq = <idigbio search shim, for records>
sort = <field to sort on>
	limit = <max results>
	offset = <skip results>

Returns idigbio record format (legacy api), plus additional top level keys with parsed index terms.

Mapping
Bulk requesting

GET /v2/mapping/<geohash|point>?q=<idigbio search shim>&gh_facet=<top level index term>&sort=<field to sort on>&limit=<max results>&offset=<skip results>
POST /v2/mapping/<geohash|point>
	q = <idigbio search shim>
gh_facet=<top level index term, only applies to geohash>
sort = <field to sort on, only applies to points>
	limit = <max results, only applies to points>
	offset = <skip results, only applies to points>

if type is point
Returns GeoJSON featurecollection record points, with the record as the properties

if type is geohash

Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property, and one or more top level index terms as sub-aggregates.

GeoJSON tile view. Returns tile bounded subsets for mapping.

GET /v2/mapping/<geohash|point><z>/<x>/<y>?q=<idigbio search shim>&gh_facet=<top level index term>&sort=<field to sort on>&limit=<max results>&offset=<skip results>
POST /v2/mapping/<geohash|point><z>/<x>/<y>
	q = <idigbio search shim>
gh_facet=<top level index term, only applies to geohash>
sort = <field to sort on, only applies to points>
	limit = <max results, only applies to points>
	offset = <skip results, only applies to points>

if type is point
Returns GeoJSON featurecollection record points, with the record as the properties

if type is geohash

Returns GeoJSON feature collection of geohash bounding boxes with the point density count as a property, and one or more top level index terms as sub-aggregates.

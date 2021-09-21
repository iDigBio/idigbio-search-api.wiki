This document is manually maintained. Additional fields may be available, and can be discovered via the "field metadata API endpoints" for [records](http://search.idigbio.org/v2/meta/fields/records), [mediarecords](http://search.idigbio.org/v2/meta/fields/mediarecords), [recordsets](http://search.idigbio.org/v2/meta/fields/recordsets), and other types.  These endpoints are generated live and are always current.

Non-indexed fields can also be searched by using the full field name as returned in the metadata API endpoint eg to search the original country as provided to iDigBio, you can refer to the field "data.dwc:country".

# Media Query Fields

These are the fields available directly when using the **mq** parameter:

field name | type
:-------------:|:--:
uuid | [String](Query-Format#all-fields)
datemodified | [Date](Query-Format#date-fields)
modified | [Date](Query-Format#date-fields)
etag | [String](Query-Format#all-fields)
version | [Number](Query-Format#numeric-fields)
recordset | [String](Query-Format#all-fields)
records | [String](Query-Format#all-fields)
hasSpecimen | [Boolean](Query-Format#boolean-fields)

# Record Query Fields

These are the fields available directly when using the **rq** parameter:

field name | type
:-------------:|:--:
associatedsequences | [String](Query-Format#all-fields)
barcodevalue | [String](Query-Format#all-fields)
basisofrecord | [String](Query-Format#all-fields)
catalognumber | [String](Query-Format#all-fields)
class | [String](Query-Format#all-fields)
collectioncode | [String](Query-Format#all-fields)
collectionid | [String](Query-Format#all-fields)
collectionname | [String](Query-Format#all-fields)
collector | [String](Query-Format#all-fields)
commonname | [String](Query-Format#all-fields)
continent | [String](Query-Format#all-fields)
country | [String](Query-Format#all-fields)
county | [String](Query-Format#all-fields)
datecollected | [Date](Query-Format#date-fields)
datemodified | [Date](Query-Format#date-fields)
earliestperiodorlowestsystem | [String](Query-Format#all-fields)
etag | [String](Query-Format#all-fields)
eventdate | [String](Query-Format#all-fields)
family | [String](Query-Format#all-fields)
fieldnumber | [String](Query-Format#all-fields)
genus | [String](Query-Format#all-fields)
geopoint | [Geopoint](Query-Format#geographic-point-fields)
hasImage | [Boolean](Query-Format#boolean-fields)
highertaxon | [String](Query-Format#all-fields)
infraspecificepithet | [String](Query-Format#all-fields)
institutioncode | [String](Query-Format#all-fields)
institutionid | [String](Query-Format#all-fields)
institutionname | [String](Query-Format#all-fields)
kingdom | [String](Query-Format#all-fields)
latestperiodorhighestsystem | [String](Query-Format#all-fields)
locality | [String](Query-Format#all-fields)
maxdepth | [Number](Query-Format#numeric-fields)
maxelevation | [Number](Query-Format#numeric-fields)
mediarecords | [String](Query-Format#all-fields)
mindepth | [Number](Query-Format#numeric-fields)
minelevation | [Number](Query-Format#numeric-fields)
municipality | [String](Query-Format#all-fields)
occurrenceid | [String](Query-Format#all-fields)
order | [String](Query-Format#all-fields)
phylum | [String](Query-Format#all-fields)
recordids | [String](Query-Format#all-fields)
recordnumber | [String](Query-Format#all-fields)
recordset | [String](Query-Format#all-fields)
scientificname | [String](Query-Format#all-fields)
specificepithet | [String](Query-Format#all-fields)
stateprovince | [String](Query-Format#all-fields)
typestatus | [String](Query-Format#all-fields)
uuid | [String](Query-Format#all-fields)
verbatimeventdate | [String](Query-Format#all-fields)
verbatimlocality | [String](Query-Format#all-fields)
version | [Number](Query-Format#numeric-fields)
waterbody | [String](Query-Format#all-fields)


# Recordset Query Fields

These are the fields available directly when using the **rsq** parameter:

field name | type
:-------------:|:--:
uuid | [String](Query-Format#all-fields)
emllink | [String](Query-Format#all-fields)
archivelink | [String](Query-Format#all-fields)
name | [String](Query-Format#all-fields)
rights | [String](Query-Format#all-fields)

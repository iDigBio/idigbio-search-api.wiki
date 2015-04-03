**Note: The examples currently reference http://beta-search.idigbio.org but this will change to the production service url (TBD) in the future.**

### View a Record by UUID 

GET {0}/v2/view/{type}/{uuid} 

```JSON
{
  "type": "records", 
  "uuid": "1db58713-1c7f-4838-802d-be784e444c4a"
} 
```

GET http://beta-search.idigbio.org/v2/view/records/1db58713-1c7f-4838-802d-be784e444c4a 

```JSON
{
  "attribution": "Removed for Brevity", 
  "uuid": "1db58713-1c7f-4838-802d-be784e444c4a", 
  "indexTerms": {
    "family": "sphagnaceae", 
    "recordset": "fccc3c1d-d9df-4ffd-b7e1-1b9eb11f95b1", 
    "stateprovince": "north carolina", 
    "county": "transylvania", 
    "phylum": "bryophyta", 
    "etag": "010537bab9e18e78cd597ae30a94e3a56b22b88a", 
    "catalognumber": "flas b59043", 
    "collector": "dana & nancy griffin, iii", 
    "continent": "north america", 
    "uuid": "1db58713-1c7f-4838-802d-be784e444c4a", 
    "countrycode": "usa", 
    "dqs": 0.42857142857142855, 
    "specificepithet": "capillifolium", 
    "institutioncode": "flas", 
    "mediarecords": [
      "d09ffb61-b3db-47de-a094-f2c9be1dc944"
    ], 
    "class": "sphagnopsida", 
    "datecollected": "1985-06-14", 
    "version": 5, 
    "recordnumber": "401", 
    "minelevation": 1774, 
    "hasImage": true, 
    "kingdom": "plantae", 
    "maxelevation": 1868, 
    "scientificname": "sphagnum capillifolium var. capillifolium", 
    "locality": "shining rock wilderness, pisgah nat'l. forest. on the art loeb trail to black balsam knob", 
    "datemodified": "2014-11-07", 
    "occurrenceid": "2157927", 
    "country": "united states", 
    "basisofrecord": "preservedspecimen", 
    "infraspecificepithet": "capillifolium", 
    "order": "sphagnales", 
    "flags": [
      "dwc_continent_added", 
      "idigbio_isocountrycode_added"
    ], 
    "verbatimeventdate": "14 june 1985", 
    "recordids": [
      "urn:uuid:177f3262-ad80-4f27-8759-0406e8cee2e4"
    ], 
    "genus": "sphagnum", 
    "eventdate": "1985-06-14"
  }, 
  "etag": "010537bab9e18e78cd597ae30a94e3a56b22b88a", 
  "version": 5, 
  "data": {
    "dwc:stateprovince": "north carolina", 
    "dwc:eventdate": "1985-06-14", 
    "dwc:county": "transylvania", 
    "symbiota:verbatimscientificname": "sphagnum capillifolium var. capillifolium", 
    "idigbio:recordid": "urn:uuid:177f3262-ad80-4f27-8759-0406e8cee2e4", 
    "dwc:order": "sphagnales", 
    "dwc:habitat": "rhododendron bald with groves of acer rubrum, a. spicatum, betula lutea & prunus pensylvanica, in seepage; on boulder in partial shade", 
    "dwc:recordnumber": "401", 
    "dwc:associatedtaxa": "acer rubrum, a. spicatum, betula lutea, prunus pensylvanica", 
    "dwc:identifiedby": "dana griffin iii", 
    "dwc:country": "united states", 
    "dwc:year": "1985", 
    "dwc:verbatimeventdate": "14 june 1985", 
    "dwc:kingdom": "plantae", 
    "dwc:rights": "http://creativecommons.org/licenses/by-nc-sa/3.0/", 
    "dwc:scientificname": "sphagnum capillifolium var. capillifolium", 
    "dwc:institutioncode": "flas", 
    "dwc:taxonrank": "var.", 
    "dwc:family": "sphagnaceae", 
    "dwc:startdayofyear": "165", 
    "dwc:phylum": "bryophyta", 
    "dwc:occurrenceid": "2157927", 
    "dcterms:references": "http://bryophyteportal.org/portal/collections/individual/index.php?occid=2157927", 
    "dwc:locality": "shining rock wilderness, pisgah nat'l. forest. on the art loeb trail to black balsam knob", 
    "dwc:minimumelevationinmeters": "1774", 
    "dwc:class": "sphagnopsida", 
    "dwc:genus": "sphagnum", 
    "dwc:specificepithet": "capillifolium", 
    "dwc:month": "6", 
    "dwc:recordedby": "dana & nancy griffin, iii", 
    "dwc:infraspecificepithet": "capillifolium", 
    "dwc:occurrenceremarks": "rho", 
    "dwc:basisofrecord": "preservedspecimen", 
    "dwc:maximumelevationinmeters": "1868", 
    "dwc:verbatimelevation": "5820-6130 ft", 
    "dcterms:modified": "2014-10-14 01:07:30", 
    "dwc:day": "14", 
    "dwc:catalognumber": "flas b59043"
  }
} 
```


---------

### Search for a Record by scientific name 

GET {0}/v2/search/?rq={rq}&limit={limit} 

```JSON
{
  "limit": 5, 
  "rq": {
    "scientificname": "puma concolor"
  }
} 
```

GET http://beta-search.idigbio.org/v2/search/?rq=%7B%22scientificname%22%3A+%22puma+concolor%22%7D&limit=5 

```JSON
{
  "lastModified": "2015-03-09T00:00:00.000Z", 
  "itemCount": 1706, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "8ce4ef4053840c277cd851ad6c1f205a4363f1b2", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsinan", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1988-06-02", 
        "dwc:highergeography": "| usa | nm | eddy |  |  |  |", 
        "dwc:enddayofyear": "154", 
        "dwc:county": "eddy", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=119-33-", 
        "dwc:maximumelevationinmeters": "1280", 
        "dcterms:language": "en", 
        "dwc:day": "2", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:119-33-", 
        "dcterms:modified": "2015-02-14", 
        "dwc:startdayofyear": "154", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "1988", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | nm | eddy | algerita blossom cave; pecos river", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:119-33-", 
        "dwc:locality": "algerita blossom cave; pecos river", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1280", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:genus": "puma", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "6", 
        "dwc:recordedby": "harris, arthur h.", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsinan", 
        "dwc:occurrencestatus": "present", 
        "dwc:occurrenceremarks": "basis for ? \"panthera\" id in harris 1993c.", 
        "dwc:preparations": "distal four-fifths metatarsal.", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1280 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "119-33-"
      }, 
      "uuid": "226a8e59-02a1-4907-8ed3-e19e8b26bf96", 
      "version": 0, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan", 
        "county": "eddy", 
        "phylum": "chordata", 
        "etag": "8ce4ef4053840c277cd851ad6c1f205a4363f1b2", 
        "catalognumber": "119-33-", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | eddy | algerita blossom cave; pecos river", 
        "uuid": "226a8e59-02a1-4907-8ed3-e19e8b26bf96", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1988-06-02", 
        "version": 0, 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "algerita blossom cave; pecos river", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:119-33-", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:119-33-"
        ], 
        "genus": "puma", 
        "eventdate": "1988-06-02"
      }
    }, 
    {
      "etag": "0878ac9f2dad7174d818882c7e39e6cdf32a0af7", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsin mid", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1968-04-11", 
        "dwc:highergeography": "| usa | nm | eddy |  |  |  |", 
        "dwc:enddayofyear": "102", 
        "dwc:county": "eddy", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-298", 
        "dwc:maximumelevationinmeters": "1280", 
        "dcterms:language": "en", 
        "dwc:day": "11", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:5-298", 
        "dcterms:modified": "2015-02-14", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "1968", 
        "dwc:genus": "puma", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:startdayofyear": "102", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:5-298", 
        "dwc:locality": "sabertooth camel maze, dry cave; pecos river", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1280", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:locationremarks": "see site 22 for dry cave references.", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "4", 
        "dwc:recordedby": "harris, arthur h. (van goebel)", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsin mid", 
        "dwc:occurrencestatus": "present", 
        "dwc:preparations": "mc i r", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1280 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "5-298"
      }, 
      "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
      "version": 1, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "etag": "0878ac9f2dad7174d818882c7e39e6cdf32a0af7", 
        "catalognumber": "5-298", 
        "collector": "harris, arthur h. (van goebel)", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1968-04-11", 
        "version": 1, 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:5-298", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-298"
        ], 
        "genus": "puma", 
        "eventdate": "1968-04-11"
      }
    }, 
    {
      "etag": "e429acaf1fc1ff4e116c93fc1a3101dccb45d16f", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsinan/holocene", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1983-12-09", 
        "dwc:highergeography": ";usa;nm;hidalgo;;;;", 
        "dwc:enddayofyear": "343", 
        "dwc:county": "hidalgo", 
        "dwc:order": "carnivora", 
        "dwc:maximumelevationinmeters": "1545", 
        "dcterms:language": "en", 
        "dwc:day": "9", 
        "dwc:scientificname": "puma concolor", 
        "dcterms:modified": "2013-12-23", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dwc:country": "united states", 
        "dwc:year": "1983", 
        "dwc:individualcount": "1", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:startdayofyear": "343", 
        "dwc:kingdom": "animalia", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa; nm; hidalgo; u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:5689-2.001", 
        "dwc:locality": "u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1545", 
        "dwc:class": "mammalia", 
        "dwc:dynamicproperties": "minimumageinyearsbeforepresent: 0; maximumageinyearsbeforepresent: >39000", 
        "dcterms:type": "physicalobject", 
        "dwc:genus": "puma", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "12", 
        "dwc:recordedby": "harris, arthur h.", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsinan/holocene", 
        "dwc:occurrencestatus": "present", 
        "dwc:occurrenceremarks": "original ahh id was ? panthera onca.", 
        "dwc:preparations": "p/4.", 
        "dwc:basisofrecord": "fossilspecimen", 
        "dwc:verbatimelevation": "1545 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia:carnivora:felidae:felinae:puma", 
        "dwc:catalognumber": "5689-2.001"
      }, 
      "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
      "version": 0, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan/holocene", 
        "county": "hidalgo", 
        "phylum": "chordata", 
        "etag": "e429acaf1fc1ff4e116c93fc1a3101dccb45d16f", 
        "catalognumber": "5689-2.001", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa; nm; hidalgo; u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1983-12-09", 
        "version": 0, 
        "minelevation": 1545, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1545, 
        "highertaxon": "mammalia:carnivora:felidae:felinae:puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "datemodified": "2014-07-24", 
        "occurrenceid": "urn:catalog:utep:fossils:5689-2.001", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "fossilspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan/holocene", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5689-2.001"
        ], 
        "genus": "puma", 
        "eventdate": "1983-12-09"
      }
    }, 
    {
      "etag": "f99177aa21515b5ac23213659d10fdc49f8d89b4", 
      "data": {
        "dwc:latestepochorhighestseries": "pleistocene", 
        "dwc:stateprovince": "texas", 
        "dwc:eventdate": "2011-06-20", 
        "dwc:highergeography": "| usa | tx | hudspeth |  |  |  |", 
        "dwc:enddayofyear": "171", 
        "dwc:county": "hudspeth", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=107-684-", 
        "dwc:maximumelevationinmeters": "1645", 
        "dcterms:language": "en", 
        "dwc:day": "20", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:107-684-", 
        "dcterms:modified": "2015-02-14", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "2011", 
        "dwc:genus": "puma", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:startdayofyear": "171", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | tx | hudspeth | sierra diablo cave; rio grande", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:107-684-", 
        "dwc:locality": "sierra diablo cave; rio grande", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1645", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:locationremarks": "e-mail received 18 dec. 2006: my name is sterling gill.  my husband's family owns the circle ranch outside van horn, tx.  decades ago a dr. william s. strain did a small dig on the ranch in one of the caves on the property.  according to our ranch foreman", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "6", 
        "dwc:recordedby": "utep archaeology", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "pleistocene", 
        "dwc:occurrencestatus": "present", 
        "dwc:preparations": "l navicular.", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1645 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "107-684-"
      }, 
      "uuid": "c20391a7-3fc7-4c27-b103-63a0db55f9bd", 
      "version": 0, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "texas", 
        "earliestepochorlowestseries": "pleistocene", 
        "county": "hudspeth", 
        "phylum": "chordata", 
        "etag": "f99177aa21515b5ac23213659d10fdc49f8d89b4", 
        "catalognumber": "107-684-", 
        "collector": "utep archaeology", 
        "verbatimlocality": "usa | tx | hudspeth | sierra diablo cave; rio grande", 
        "uuid": "c20391a7-3fc7-4c27-b103-63a0db55f9bd", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "2011-06-20", 
        "version": 0, 
        "minelevation": 1645, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1645, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sierra diablo cave; rio grande", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:107-684-", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "pleistocene", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:107-684-"
        ], 
        "genus": "puma", 
        "eventdate": "2011-06-20"
      }
    }, 
    {
      "etag": "6d6284b900a176a7af86d17618d5e0970557e361", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsin mid", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1970-06-26", 
        "dwc:highergeography": "| usa | nm | eddy |  |  |  |", 
        "dwc:enddayofyear": "177", 
        "dwc:county": "eddy", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-217", 
        "dwc:maximumelevationinmeters": "1280", 
        "dcterms:language": "en", 
        "dwc:day": "26", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:5-217", 
        "dcterms:modified": "2015-02-14", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "1970", 
        "dwc:genus": "puma", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:startdayofyear": "177", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:5-217", 
        "dwc:locality": "sabertooth camel maze, dry cave; pecos river", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1280", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:locationremarks": "see site 22 for dry cave references.", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "6", 
        "dwc:recordedby": "wingo, ed m.", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsin mid", 
        "dwc:occurrencestatus": "present", 
        "dwc:preparations": "distal end fibula.", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1280 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "5-217"
      }, 
      "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
      "version": 1, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "etag": "6d6284b900a176a7af86d17618d5e0970557e361", 
        "catalognumber": "5-217", 
        "collector": "wingo, ed m.", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1970-06-26", 
        "version": 1, 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:5-217", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-217"
        ], 
        "genus": "puma", 
        "eventdate": "1970-06-26"
      }
    }
  ]
} 
```


---------

### Search for a Record by scientific name, using POST (for large queries) 

POST {0}/v2/search/?limit={limit} 

```JSON
{
  "limit": 5
} 
```

POST http://beta-search.idigbio.org/v2/search/?limit=5 

{
  "rq": {
    "scientificname": "puma concolor"
  }
}
```JSON
{
  "lastModified": "2015-03-09T00:00:00.000Z", 
  "itemCount": 1706, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "0878ac9f2dad7174d818882c7e39e6cdf32a0af7", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsin mid", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1968-04-11", 
        "dwc:highergeography": "| usa | nm | eddy |  |  |  |", 
        "dwc:enddayofyear": "102", 
        "dwc:county": "eddy", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-298", 
        "dwc:maximumelevationinmeters": "1280", 
        "dcterms:language": "en", 
        "dwc:day": "11", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:5-298", 
        "dcterms:modified": "2015-02-14", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "1968", 
        "dwc:genus": "puma", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:startdayofyear": "102", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:5-298", 
        "dwc:locality": "sabertooth camel maze, dry cave; pecos river", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1280", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:locationremarks": "see site 22 for dry cave references.", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "4", 
        "dwc:recordedby": "harris, arthur h. (van goebel)", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsin mid", 
        "dwc:occurrencestatus": "present", 
        "dwc:preparations": "mc i r", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1280 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "5-298"
      }, 
      "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
      "version": 1, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "etag": "0878ac9f2dad7174d818882c7e39e6cdf32a0af7", 
        "catalognumber": "5-298", 
        "collector": "harris, arthur h. (van goebel)", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1968-04-11", 
        "version": 1, 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:5-298", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-298"
        ], 
        "genus": "puma", 
        "eventdate": "1968-04-11"
      }
    }, 
    {
      "etag": "8ce4ef4053840c277cd851ad6c1f205a4363f1b2", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsinan", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1988-06-02", 
        "dwc:highergeography": "| usa | nm | eddy |  |  |  |", 
        "dwc:enddayofyear": "154", 
        "dwc:county": "eddy", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=119-33-", 
        "dwc:maximumelevationinmeters": "1280", 
        "dcterms:language": "en", 
        "dwc:day": "2", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:119-33-", 
        "dcterms:modified": "2015-02-14", 
        "dwc:startdayofyear": "154", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "1988", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | nm | eddy | algerita blossom cave; pecos river", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:119-33-", 
        "dwc:locality": "algerita blossom cave; pecos river", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1280", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:genus": "puma", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "6", 
        "dwc:recordedby": "harris, arthur h.", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsinan", 
        "dwc:occurrencestatus": "present", 
        "dwc:occurrenceremarks": "basis for ? \"panthera\" id in harris 1993c.", 
        "dwc:preparations": "distal four-fifths metatarsal.", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1280 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "119-33-"
      }, 
      "uuid": "226a8e59-02a1-4907-8ed3-e19e8b26bf96", 
      "version": 0, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan", 
        "county": "eddy", 
        "phylum": "chordata", 
        "etag": "8ce4ef4053840c277cd851ad6c1f205a4363f1b2", 
        "catalognumber": "119-33-", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | eddy | algerita blossom cave; pecos river", 
        "uuid": "226a8e59-02a1-4907-8ed3-e19e8b26bf96", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1988-06-02", 
        "version": 0, 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "algerita blossom cave; pecos river", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:119-33-", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:119-33-"
        ], 
        "genus": "puma", 
        "eventdate": "1988-06-02"
      }
    }, 
    {
      "etag": "e429acaf1fc1ff4e116c93fc1a3101dccb45d16f", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsinan/holocene", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1983-12-09", 
        "dwc:highergeography": ";usa;nm;hidalgo;;;;", 
        "dwc:enddayofyear": "343", 
        "dwc:county": "hidalgo", 
        "dwc:order": "carnivora", 
        "dwc:maximumelevationinmeters": "1545", 
        "dcterms:language": "en", 
        "dwc:day": "9", 
        "dwc:scientificname": "puma concolor", 
        "dcterms:modified": "2013-12-23", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dwc:country": "united states", 
        "dwc:year": "1983", 
        "dwc:individualcount": "1", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:startdayofyear": "343", 
        "dwc:kingdom": "animalia", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa; nm; hidalgo; u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:5689-2.001", 
        "dwc:locality": "u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1545", 
        "dwc:class": "mammalia", 
        "dwc:dynamicproperties": "minimumageinyearsbeforepresent: 0; maximumageinyearsbeforepresent: >39000", 
        "dcterms:type": "physicalobject", 
        "dwc:genus": "puma", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "12", 
        "dwc:recordedby": "harris, arthur h.", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsinan/holocene", 
        "dwc:occurrencestatus": "present", 
        "dwc:occurrenceremarks": "original ahh id was ? panthera onca.", 
        "dwc:preparations": "p/4.", 
        "dwc:basisofrecord": "fossilspecimen", 
        "dwc:verbatimelevation": "1545 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia:carnivora:felidae:felinae:puma", 
        "dwc:catalognumber": "5689-2.001"
      }, 
      "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
      "version": 0, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan/holocene", 
        "county": "hidalgo", 
        "phylum": "chordata", 
        "etag": "e429acaf1fc1ff4e116c93fc1a3101dccb45d16f", 
        "catalognumber": "5689-2.001", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa; nm; hidalgo; u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1983-12-09", 
        "version": 0, 
        "minelevation": 1545, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1545, 
        "highertaxon": "mammalia:carnivora:felidae:felinae:puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "u-bar cave, la 5689, apparently ownership transferred to blm. with transfer to blm, am reverting to straight cataloging system rather than mnm system except where grid.specimen number already established under one of my field number. this starts with cat. no. 172...grid system map saved in database cat 7 folder as u-bargrid.pdf.., internal - playas valley", 
        "datemodified": "2014-07-24", 
        "occurrenceid": "urn:catalog:utep:fossils:5689-2.001", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "fossilspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan/holocene", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5689-2.001"
        ], 
        "genus": "puma", 
        "eventdate": "1983-12-09"
      }
    }, 
    {
      "etag": "f99177aa21515b5ac23213659d10fdc49f8d89b4", 
      "data": {
        "dwc:latestepochorhighestseries": "pleistocene", 
        "dwc:stateprovince": "texas", 
        "dwc:eventdate": "2011-06-20", 
        "dwc:highergeography": "| usa | tx | hudspeth |  |  |  |", 
        "dwc:enddayofyear": "171", 
        "dwc:county": "hudspeth", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=107-684-", 
        "dwc:maximumelevationinmeters": "1645", 
        "dcterms:language": "en", 
        "dwc:day": "20", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:107-684-", 
        "dcterms:modified": "2015-02-14", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "2011", 
        "dwc:genus": "puma", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:startdayofyear": "171", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | tx | hudspeth | sierra diablo cave; rio grande", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:107-684-", 
        "dwc:locality": "sierra diablo cave; rio grande", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1645", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:locationremarks": "e-mail received 18 dec. 2006: my name is sterling gill.  my husband's family owns the circle ranch outside van horn, tx.  decades ago a dr. william s. strain did a small dig on the ranch in one of the caves on the property.  according to our ranch foreman", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "6", 
        "dwc:recordedby": "utep archaeology", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "pleistocene", 
        "dwc:occurrencestatus": "present", 
        "dwc:preparations": "l navicular.", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1645 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "107-684-"
      }, 
      "uuid": "c20391a7-3fc7-4c27-b103-63a0db55f9bd", 
      "version": 0, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "texas", 
        "earliestepochorlowestseries": "pleistocene", 
        "county": "hudspeth", 
        "phylum": "chordata", 
        "etag": "f99177aa21515b5ac23213659d10fdc49f8d89b4", 
        "catalognumber": "107-684-", 
        "collector": "utep archaeology", 
        "verbatimlocality": "usa | tx | hudspeth | sierra diablo cave; rio grande", 
        "uuid": "c20391a7-3fc7-4c27-b103-63a0db55f9bd", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "2011-06-20", 
        "version": 0, 
        "minelevation": 1645, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1645, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sierra diablo cave; rio grande", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:107-684-", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "pleistocene", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:107-684-"
        ], 
        "genus": "puma", 
        "eventdate": "2011-06-20"
      }
    }, 
    {
      "etag": "6d6284b900a176a7af86d17618d5e0970557e361", 
      "data": {
        "dwc:latestepochorhighestseries": "wisconsin mid", 
        "dwc:stateprovince": "new mexico", 
        "dwc:eventdate": "1970-06-26", 
        "dwc:highergeography": "| usa | nm | eddy |  |  |  |", 
        "dwc:enddayofyear": "177", 
        "dwc:county": "eddy", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-217", 
        "dwc:maximumelevationinmeters": "1280", 
        "dcterms:language": "en", 
        "dwc:day": "26", 
        "dwc:scientificname": "puma concolor", 
        "id": "urn:catalog:utep:fossils:5-217", 
        "dcterms:modified": "2015-02-14", 
        "dwc:identifiedby": "harris, arthur h.", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:country": "united states", 
        "dwc:year": "1970", 
        "dwc:genus": "puma", 
        "dwc:individualcount": "1", 
        "dwc:institutioncode": "utep", 
        "dwc:taxonrank": "species", 
        "dwc:continent": "north america", 
        "dwc:family": "felidae", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:kingdom": "animalia", 
        "dwc:startdayofyear": "177", 
        "dwc:collectioncode": "fossils", 
        "dwc:verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:catalog:utep:fossils:5-217", 
        "dwc:locality": "sabertooth camel maze, dry cave; pecos river", 
        "dwc:institutionid": "http://grbio.org/cool/gq95-3z97", 
        "dwc:minimumelevationinmeters": "1280", 
        "dwc:class": "mammalia", 
        "dcterms:type": "physicalobject", 
        "dwc:locationremarks": "see site 22 for dry cave references.", 
        "dwc:specificepithet": "concolor", 
        "dwc:countrycode": "us", 
        "dwc:month": "6", 
        "dwc:recordedby": "wingo, ed m.", 
        "dwc:vernacularname": "mountain lion", 
        "dwc:earliestepochorlowestseries": "wisconsin mid", 
        "dwc:occurrencestatus": "present", 
        "dwc:preparations": "distal end fibula.", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:verbatimelevation": "1280 m", 
        "dwc:establishmentmeans": "native", 
        "dwc:higherclassification": "mammalia | carnivora | felidae | felinae | puma", 
        "dwc:catalognumber": "5-217"
      }, 
      "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
      "version": 1, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "etag": "6d6284b900a176a7af86d17618d5e0970557e361", 
        "catalognumber": "5-217", 
        "collector": "wingo, ed m.", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
        "countrycode": "usa", 
        "dqs": 0.5178571428571429, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1970-06-26", 
        "version": 1, 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-02-22", 
        "occurrenceid": "urn:catalog:utep:fossils:5-217", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "idigbio_isocountrycode_added"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-217"
        ], 
        "genus": "puma", 
        "eventdate": "1970-06-26"
      }
    }
  ]
} 
```


---------

### Search for a Records that have images 

GET {0}/v2/search/?rq={rq}&limit={limit} 

```JSON
{
  "limit": 5, 
  "rq": {
    "scientificname": "puma concolor", 
    "hasImage": true
  }
} 
```

GET http://beta-search.idigbio.org/v2/search/?rq=%7B%22scientificname%22%3A+%22puma+concolor%22%2C+%22hasImage%22%3A+true%7D&limit=5 

```JSON
{
  "lastModified": "1970-01-01T00:00:00.000Z", 
  "itemCount": 1, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "5e3ebe884e05e36633bae64e4cbf8d9bd9574a1e", 
      "data": {
        "dwc:stateprovince": "mato grosso", 
        "dwc:georeferenceddate": "2012-07-08 00:00:00.0", 
        "dwc:eventdate": "1925-11-25", 
        "dwc:highergeography": "south america, brazil, mato grosso", 
        "dwc:enddayofyear": "329", 
        "dwc:kingdom": "animalia", 
        "dwc:order": "carnivora", 
        "dcterms:references": "http://arctos.database.museum/guid/dmns:mamm:2390", 
        "dwc:recordnumber": "69", 
        "dwc:identificationqualifier": "a", 
        "dwc:locationaccordingto": "unknown", 
        "dcterms:language": "en", 
        "dwc:georeferenceprotocol": "geolocate", 
        "dwc:coordinateuncertaintyinmeters": "3036", 
        "id": "urn:occurrence:arctos:dmns:mamm:2390:1567886", 
        "dwc:identifiedby": "frederic walter miller", 
        "dwc:individualcount": "1", 
        "dwc:country": "brazil", 
        "dwc:othercatalognumbers": "collector number=69", 
        "dwc:verbatimeventdate": "25 november 1925", 
        "dcterms:accessrights": "http://vertnet.org/resources/norms.html", 
        "dwc:dateidentified": "1925-11-25", 
        "dwc:institutioncode": "dmns", 
        "dwc:genus": "puma", 
        "dwc:continent": "south america", 
        "dwc:family": "felidae", 
        "dwc:sex": "male", 
        "dwc:nomenclaturalcode": "iczn", 
        "dwc:individualid": "http://arctos.database.museum/guid/dmns:mamm:2390", 
        "dwc:basisofrecord": "preservedspecimen", 
        "dwc:typestatus": "voucher of <a href=\"http://arctos.database.museum/name/puma concolor\">puma concolor</a>, page 15 in <a href=\"http://arctos.database.museum/publication/10006576\">miller, fw. 1930</a>", 
        "dwc:collectioncode": "mammal specimens", 
        "dwc:georeferencedby": "unknown", 
        "dwc:verbatimlocality": "south america, brazil, matto grosso, descalvados", 
        "dwc:decimallatitude": "-16.734548", 
        "dwc:phylum": "chordata", 
        "dwc:occurrenceid": "urn:occurrence:arctos:dmns:mamm:2390:1567886", 
        "dwc:locality": "descalvados", 
        "dwc:institutionid": "urn:lsid:biocol.org:col:35013", 
        "dwc:class": "mammalia", 
        "dwc:year": "1925", 
        "dwc:dynamicproperties": "sex=male", 
        "dcterms:type": "physicalobject", 
        "dcterms:modified": "2014-10-21 11:42:01.0", 
        "dwc:specificepithet": "concolor", 
        "dwc:previousidentifications": "<i>puma concolor</i> (accepted id) identified by frederic walter miller on 1925-11-25; method: legacy<br><i>puma concolor</i> identified by frederic walter miller <i>sensu</i> <a href=\"http://arctos.database.museum/publication/10006576\">miller, fw. 1930</a>; method: field", 
        "dwc:recordedby": "collector(s): dmnh south american expedition, john gordon ramsay", 
        "dwc:month": "11", 
        "dwc:identificationverificationstatus": "legacy", 
        "dwc:day": "25", 
        "dwc:decimallongitude": "-57.751842", 
        "dwc:georeferenceverificationstatus": "unverified", 
        "dcterms:rights": "http://creativecommons.org/publicdomain/zero/1.0/", 
        "dwc:georeferencesources": "geolocate", 
        "dwc:associatedmedia": "http://arctos.database.museum/mediasearch.cfm?collection_object_id=21869295", 
        "dwc:scientificname": "puma concolor", 
        "dwc:establishmentmeans": "wild caught", 
        "dwc:higherclassification": "animalia; chordata; mammalia; carnivora; felidae;  (linnaeus, 1758)", 
        "dwc:catalognumber": "2390"
      }, 
      "uuid": "3ba3aeba-3f20-4172-9a04-88cd4429766e", 
      "version": 1, 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "0e2f3962-e905-48f2-a1c6-19d16e2bd5ba", 
        "stateprovince": "mato grosso", 
        "basisofrecord": "preservedspecimen", 
        "phylum": "chordata", 
        "etag": "5e3ebe884e05e36633bae64e4cbf8d9bd9574a1e", 
        "catalognumber": "2390", 
        "collector": "collector(s): dmnh south american expedition, john gordon ramsay", 
        "verbatimlocality": "south america, brazil, matto grosso, descalvados", 
        "uuid": "3ba3aeba-3f20-4172-9a04-88cd4429766e", 
        "countrycode": "bra", 
        "dqs": 0.4642857142857143, 
        "specificepithet": "concolor", 
        "institutioncode": "dmns", 
        "mediarecords": [
          "fd8b6d08-8ed7-4423-bb8d-f8e61f0848e7"
        ], 
        "continent": "south america", 
        "datecollected": "1925-11-25", 
        "version": 1, 
        "typestatus": "voucher of <a href=\"http://arctos.database.museum/name/puma concolor\">puma concolor</a>, page 15 in <a href=\"http://arctos.database.museum/publication/10006576\">miller, fw. 1930</a>", 
        "recordnumber": "69", 
        "hasImage": true, 
        "kingdom": "animalia", 
        "highertaxon": "animalia; chordata; mammalia; carnivora; felidae;  (linnaeus, 1758)", 
        "scientificname": "puma concolor", 
        "locality": "descalvados", 
        "class": "mammalia", 
        "occurrenceid": "urn:occurrence:arctos:dmns:mamm:2390:1567886", 
        "institutionid": "urn:lsid:biocol.org:col:35013", 
        "country": "brazil", 
        "geopoint": {
          "lat": -16.734548, 
          "lon": -57.751842
        }, 
        "collectioncode": "mammal specimens", 
        "order": "carnivora", 
        "flags": [
          "geopoint_datum_missing", 
          "idigbio_isocountrycode_added"
        ], 
        "verbatimeventdate": "25 november 1925", 
        "recordids": [
          "0e2f3962-e905-48f2-a1c6-19d16e2bd5ba\\urn:occurrence:arctos:dmns:mamm:2390:1567886"
        ], 
        "genus": "puma", 
        "eventdate": "1925-11-25"
      }
    }
  ]
} 
```


---------

### Search for a MediaRecords by record property 

GET {0}/v2/media/?rq={rq}&limit={limit} 

```JSON
{
  "limit": 5, 
  "rq": {
    "scientificname": "puma concolor", 
    "hasImage": true
  }
} 
```

GET http://beta-search.idigbio.org/v2/media/?rq=%7B%22scientificname%22%3A+%22puma+concolor%22%2C+%22hasImage%22%3A+true%7D&limit=5 

```JSON
{
  "lastModified": "2014-08-11T00:00:00.000Z", 
  "itemCount": 1, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "fbf8aa861974205fa456148b3a50e2e1b6de8c9f", 
      "data": {
        "dcterms:type": "image", 
        "dcterms:format": "image/jpeg", 
        "dcterms:references": "http://arctos.database.museum/media/10323136", 
        "coreid": "urn:occurrence:arctos:dmns:mamm:2390:1567886", 
        "dcterms:identifier": "http://arctos.database.museum/exit.cfm?target=http://arctos.database.museum/mediauploads/demboski/dmns2390.jpeg", 
        "dcterms:created": "1930"
      }, 
      "uuid": "fd8b6d08-8ed7-4423-bb8d-f8e61f0848e7", 
      "version": 0, 
      "indexTerms": {
        "hasSpecimen": true, 
        "uuid": "fd8b6d08-8ed7-4423-bb8d-f8e61f0848e7", 
        "dqs": 0, 
        "recordset": "0e2f3962-e905-48f2-a1c6-19d16e2bd5ba", 
        "records": [
          "3ba3aeba-3f20-4172-9a04-88cd4429766e"
        ], 
        "etag": "fbf8aa861974205fa456148b3a50e2e1b6de8c9f", 
        "flags": [], 
        "version": 0, 
        "datemodified": "2014-08-11"
      }
    }
  ]
} 
```


---------

### Create a heat map for a scientific name 

GET {0}/v2/mapping/?rq={rq}&type={type} 

```JSON
{
  "type": "geohash", 
  "rq": {
    "genus": "acer"
  }
} 
```

GET http://beta-search.idigbio.org/v2/mapping/?rq=%7B%22genus%22%3A+%22acer%22%7D&type=geohash 

{
  "tiles": "http://beta-search.idigbio.org/v2/mapping/rqD0oP1y/{z}/{x}/{y}.png", 
  "attribution": "Removed for Brevity", 
  "lastModified": "2015-03-09T00:00:00.000Z", 
  "geojson": "http://beta-search.idigbio.org/v2/mapping/rqD0oP1y/{z}/{x}/{y}.json", 
  "utf8grid": "http://beta-search.idigbio.org/v2/mapping/rqD0oP1y/{z}/{x}/{y}.grid.json", 
  "points": "http://beta-search.idigbio.org/v2/mapping/rqD0oP1y/points", 
  "mapDefinition": {
    "threshold": 5000, 
    "style": {
      "scale": "YlOrRd", 
      "pointScale": "Paired", 
      "styleOn": "scientificname"
    }, 
    "type": "geohash", 
    "rq": {
      "genus": "acer"
    }
  }, 
  "itemCount": 6016, 
  "shortCode": "rqD0oP1y"
}
See 5.png for example map return

---------

### Create a point map for a scientific name 

GET {0}/v2/mapping/?rq={rq}&type={type} 

```JSON
{
  "type": "points", 
  "rq": {
    "genus": "acer"
  }
} 
```

GET http://beta-search.idigbio.org/v2/mapping/?rq=%7B%22genus%22%3A+%22acer%22%7D&type=points 

{
  "tiles": "http://beta-search.idigbio.org/v2/mapping/nyNLpkNA/{z}/{x}/{y}.png", 
  "attribution": "Removed for Brevity", 
  "lastModified": "2015-03-09T00:00:00.000Z", 
  "geojson": "http://beta-search.idigbio.org/v2/mapping/nyNLpkNA/{z}/{x}/{y}.json", 
  "utf8grid": "http://beta-search.idigbio.org/v2/mapping/nyNLpkNA/{z}/{x}/{y}.grid.json", 
  "points": "http://beta-search.idigbio.org/v2/mapping/nyNLpkNA/points", 
  "mapDefinition": {
    "threshold": 5000, 
    "style": {
      "scale": "YlOrRd", 
      "pointScale": "Paired", 
      "styleOn": "scientificname"
    }, 
    "type": "points", 
    "rq": {
      "genus": "acer"
    }
  }, 
  "itemCount": 6016, 
  "shortCode": "nyNLpkNA"
}
See 6.png for example map return

---------

### Create a summary of kingdom and phylum data 

GET {0}/v2/summary/top/records/?fields={fields} 

```JSON
{
  "count": 10, 
  "fields": [
    "kingdom", 
    "phylum"
  ]
} 
```

GET http://beta-search.idigbio.org/v2/summary/top/records/?fields=%5B%22kingdom%22%2C+%22phylum%22%5D 

```JSON
{
  "itemCount": 26517552, 
  "scientificname": {
    "undetermined": {
      "itemCount": 30856
    }, 
    "aphodius": {
      "itemCount": 34115
    }, 
    "unidentified": {
      "itemCount": 45970
    }, 
    "hymenoptera": {
      "itemCount": 46094
    }, 
    "aleocharinae": {
      "itemCount": 52185
    }, 
    "plethodon cinereus": {
      "itemCount": 35383
    }, 
    "curculionidae": {
      "itemCount": 33623
    }, 
    "peromyscus maniculatus": {
      "itemCount": 40241
    }, 
    "uta stansburiana": {
      "itemCount": 39819
    }, 
    "diptera": {
      "itemCount": 33085
    }
  }
} 
```


---------

### Get the number of Records for a search by scientific name 

GET {0}/v2/summary/count/records/?rq={rq} 

```JSON
{
  "rq": {
    "scientificname": "puma concolor"
  }
} 
```

GET http://beta-search.idigbio.org/v2/summary/count/records/?rq=%7B%22scientificname%22%3A+%22puma+concolor%22%7D 

```JSON
{
  "itemCount": 1706
} 
```


---------

### Get the number of MediaRecords for a search by record property 

GET {0}/v2/summary/count/media/?rq={rq} 

```JSON
{
  "rq": {
    "scientificname": "puma concolor"
  }
} 
```

GET http://beta-search.idigbio.org/v2/summary/count/media/?rq=%7B%22scientificname%22%3A+%22puma+concolor%22%7D 

```JSON
{
  "itemCount": 1
} 
```


---------

### Get the histogram of Collection Dates for a search by record property, for the last 10 years 

GET {0}/v2/summary/datehist/?rq={rq}&top_fields={top_fields}&minDate={minDate} 

```JSON
{
  "top_fields": [
    "institutioncode"
  ], 
  "rq": {
    "scientificname": "puma concolor"
  }, 
  "minDate": "2005-01-01"
} 
```

GET http://beta-search.idigbio.org/v2/summary/datehist/?rq=%7B%22scientificname%22%3A+%22puma+concolor%22%7D&top_fields=%5B%22institutioncode%22%5D&minDate=2005-01-01 

```JSON
{
  "dates": {
    "2012-01-01": {
      "institutioncode": {
        "utep": {
          "itemCount": 2
        }, 
        "flmnh": {
          "itemCount": 17
        }, 
        "msb": {
          "itemCount": 63
        }
      }, 
      "itemCount": 82
    }, 
    "2006-01-01": {
      "institutioncode": {
        "dmns": {
          "itemCount": 3
        }, 
        "flmnh": {
          "itemCount": 12
        }, 
        "msb": {
          "itemCount": 14
        }
      }, 
      "itemCount": 29
    }, 
    "2010-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 10
        }, 
        "msb": {
          "itemCount": 1
        }
      }, 
      "itemCount": 11
    }, 
    "2009-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 15
        }, 
        "msb": {
          "itemCount": 2
        }
      }, 
      "itemCount": 17
    }, 
    "2005-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 11
        }, 
        "msb": {
          "itemCount": 13
        }, 
        "crcm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 25
    }, 
    "2007-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 20
        }, 
        "msb": {
          "itemCount": 5
        }
      }, 
      "itemCount": 25
    }, 
    "2013-01-01": {
      "institutioncode": {
        "utep": {
          "itemCount": 3
        }, 
        "flmnh": {
          "itemCount": 12
        }, 
        "msb": {
          "itemCount": 1
        }
      }, 
      "itemCount": 16
    }, 
    "2008-01-01": {
      "institutioncode": {
        "cas": {
          "itemCount": 1
        }, 
        "sbmnh": {
          "itemCount": 1
        }, 
        "flmnh": {
          "itemCount": 17
        }, 
        "msb": {
          "itemCount": 3
        }, 
        "nysm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 23
    }, 
    "2011-01-01": {
      "institutioncode": {
        "utep": {
          "itemCount": 4
        }, 
        "flmnh": {
          "itemCount": 18
        }, 
        "msb": {
          "itemCount": 99
        }, 
        "nysm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 122
    }, 
    "2015-01-01": {
      "institutioncode": {
        "dmns": {
          "itemCount": 2
        }
      }, 
      "itemCount": 2
    }
  }, 
  "itemCount": 1706, 
  "rangeCount": 352
} 
```


---------

### Get the list of available fields for the record type 

GET {0}/v2/meta/fields/{type} 

```JSON
{
  "type": "records"
} 
```

GET http://beta-search.idigbio.org/v2/meta/fields/records 

```JSON
{
  "individualcount": {
    "fieldName": "individualcount", 
    "type": "float"
  }, 
  "barcodevalue": {
    "fieldName": "barcodevalue", 
    "type": "string"
  }, 
  "version": {
    "fieldName": "version", 
    "type": "integer"
  }, 
  "family": {
    "fieldName": "family", 
    "type": "string"
  }, 
  "recordset": {
    "fieldName": "recordset", 
    "type": "string"
  }, 
  "maxdepth": {
    "fieldName": "maxdepth", 
    "type": "float"
  }, 
  "stateprovince": {
    "fieldName": "stateprovince", 
    "type": "string"
  }, 
  "catalognumber": {
    "fieldName": "catalognumber", 
    "type": "string"
  }, 
  "municipality": {
    "fieldName": "municipality", 
    "type": "string"
  }, 
  "infraspecificepithet": {
    "fieldName": "infraspecificepithet", 
    "type": "string"
  }, 
  "county": {
    "fieldName": "county", 
    "type": "string"
  }, 
  "earliestperiodorlowestsystem": {
    "fieldName": "earliestperiodorlowestsystem", 
    "type": "string"
  }, 
  "maxelevation": {
    "fieldName": "maxelevation", 
    "type": "float"
  }, 
  "waterbody": {
    "fieldName": "waterbody", 
    "type": "string"
  }, 
  "earliestepochorlowestseries": {
    "fieldName": "earliestepochorlowestseries", 
    "type": "string"
  }, 
  "query": {
    "filtered": {
      "filter": {
        "missing": {
          "field": {
            "fieldName": "query.filtered.filter.missing.field", 
            "type": "string"
          }
        }
      }
    }
  }, 
  "latestperiodorhighestsystem": {
    "fieldName": "latestperiodorhighestsystem", 
    "type": "string"
  }, 
  "collector": {
    "fieldName": "collector", 
    "type": "string"
  }, 
  "continent": {
    "fieldName": "continent", 
    "type": "string"
  }, 
  "size": {
    "fieldName": "size", 
    "type": "long"
  }, 
  "member": {
    "fieldName": "member", 
    "type": "string"
  }, 
  "group": {
    "fieldName": "group", 
    "type": "string"
  }, 
  "uuid": {
    "fieldName": "uuid", 
    "type": "string"
  }, 
  "countrycode": {
    "fieldName": "countrycode", 
    "type": "string"
  }, 
  "basisofrecord": {
    "fieldName": "basisofrecord", 
    "type": "string"
  }, 
  "specificepithet": {
    "fieldName": "specificepithet", 
    "type": "string"
  }, 
  "institutioncode": {
    "fieldName": "institutioncode", 
    "type": "string"
  }, 
  "institutionname": {
    "fieldName": "institutionname", 
    "type": "string"
  }, 
  "mediarecords": {
    "fieldName": "mediarecords", 
    "type": "string"
  }, 
  "datemodified": {
    "fieldName": "datemodified", 
    "type": "date"
  }, 
  "datecollected": {
    "fieldName": "datecollected", 
    "type": "date"
  }, 
  "etag": {
    "fieldName": "etag", 
    "type": "string"
  }, 
  "typestatus": {
    "fieldName": "typestatus", 
    "type": "string"
  }, 
  "geopoint": {
    "fieldName": "geopoint", 
    "type": "geo_point"
  }, 
  "mindepth": {
    "fieldName": "mindepth", 
    "type": "float"
  }, 
  "flags": {
    "fieldName": "flags", 
    "type": "string"
  }, 
  "recordnumber": {
    "fieldName": "recordnumber", 
    "type": "string"
  }, 
  "minelevation": {
    "fieldName": "minelevation", 
    "type": "float"
  }, 
  "hasImage": {
    "fieldName": "hasImage", 
    "type": "boolean"
  }, 
  "kingdom": {
    "fieldName": "kingdom", 
    "type": "string"
  }, 
  "lowestbiostratigraphiczone": {
    "fieldName": "lowestbiostratigraphiczone", 
    "type": "string"
  }, 
  "collectionname": {
    "fieldName": "collectionname", 
    "type": "string"
  }, 
  "highertaxon": {
    "fieldName": "highertaxon", 
    "type": "string"
  }, 
  "collectionid": {
    "fieldName": "collectionid", 
    "type": "string"
  }, 
  "earliesteraorlowesterathem": {
    "fieldName": "earliesteraorlowesterathem", 
    "type": "string"
  }, 
  "commonname": {
    "fieldName": "commonname", 
    "type": "string"
  }, 
  "formation": {
    "fieldName": "formation", 
    "type": "string"
  }, 
  "locality": {
    "fieldName": "locality", 
    "type": "string"
  }, 
  "verbatimlocality": {
    "fieldName": "verbatimlocality", 
    "type": "string"
  }, 
  "latesteraorhighesterathem": {
    "fieldName": "latesteraorhighesterathem", 
    "type": "string"
  }, 
  "data": {
    "idigbio:version": {
      "fieldName": "data.idigbio:version", 
      "type": "long"
    }, 
    "idigbio:createdBy": {
      "fieldName": "data.idigbio:createdBy", 
      "type": "string"
    }, 
    "idigbio:links": {
      "mediarecord": {
        "fieldName": "data.idigbio:links.mediarecord", 
        "type": "string"
      }, 
      "owner": {
        "fieldName": "data.idigbio:links.owner", 
        "type": "string"
      }, 
      "recordset": {
        "fieldName": "data.idigbio:links.recordset", 
        "type": "string"
      }, 
      "publisher": {
        "fieldName": "data.idigbio:links.publisher", 
        "type": "string"
      }
    }, 
    "idigbio:uuid": {
      "fieldName": "data.idigbio:uuid", 
      "type": "string"
    }, 
    "idigbio:data": {
      "inhs:dead": {
        "fieldName": "data.idigbio:data.inhs:dead", 
        "type": "string"
      }, 
      "inhs:total_Males": {
        "fieldName": "data.idigbio:data.inhs:total_Males", 
        "type": "string"
      }, 
      "dwc:county": {
        "fieldName": "data.idigbio:data.dwc:county", 
        "type": "string"
      }, 
      "dwc:locality": {
        "fieldName": "data.idigbio:data.dwc:locality", 
        "type": "string"
      }, 
      "idigbio:tribe": {
        "fieldName": "data.idigbio:data.idigbio:tribe", 
        "type": "string"
      }, 
      "dwc:infraspecificEpithet": {
        "fieldName": "data.idigbio:data.dwc:infraspecificEpithet", 
        "type": "string"
      }, 
      "dwc:earliestEonOrLowestEonothem": {
        "fieldName": "data.idigbio:data.dwc:earliestEonOrLowestEonothem", 
        "type": "string"
      }, 
      "dwc:rightsHolder": {
        "fieldName": "data.idigbio:data.dwc:rightsHolder", 
        "type": "string"
      }, 
      "dwc:lifeStage": {
        "fieldName": "data.idigbio:data.dwc:lifeStage", 
        "type": "string"
      }, 
      "dwc:taxonomicStatus": {
        "fieldName": "data.idigbio:data.dwc:taxonomicStatus", 
        "type": "string"
      }, 
      "inhs:juv_females": {
        "fieldName": "data.idigbio:data.inhs:juv_females", 
        "type": "string"
      }, 
      "inhs:locationTrs": {
        "fieldName": "data.idigbio:data.inhs:locationTrs", 
        "type": "string"
      }, 
      "inhs:location_Basin": {
        "fieldName": "data.idigbio:data.inhs:location_Basin", 
        "type": "string"
      }, 
      "dwc:earliestAgeOrLowestStage": {
        "fieldName": "data.idigbio:data.dwc:earliestAgeOrLowestStage", 
        "type": "string"
      }, 
      "inhs:superfamily": {
        "fieldName": "data.idigbio:data.inhs:superfamily", 
        "type": "string"
      }, 
      "dwc:ownerInstitutionCode": {
        "fieldName": "data.idigbio:data.dwc:ownerInstitutionCode", 
        "type": "string"
      }, 
      "dwc:taxonRank": {
        "fieldName": "data.idigbio:data.dwc:taxonRank", 
        "type": "string"
      }, 
      "dwc:bed": {
        "fieldName": "data.idigbio:data.dwc:bed", 
        "type": "string"
      }, 
      "dwc:country": {
        "fieldName": "data.idigbio:data.dwc:country", 
        "type": "string"
      }, 
      "dwc:verbatimDepth": {
        "fieldName": "data.idigbio:data.dwc:verbatimDepth", 
        "type": "string"
      }, 
      "inhs:instars_Female": {
        "fieldName": "data.idigbio:data.inhs:instars_Female", 
        "type": "string"
      }, 
      "dwc:identificationID": {
        "fieldName": "data.idigbio:data.dwc:identificationID", 
        "type": "string"
      }, 
      "dcterms:source": {
        "fieldName": "data.idigbio:data.dcterms:source", 
        "type": "string"
      }, 
      "dwc:maximumElevationInMeters": {
        "fieldName": "data.idigbio:data.dwc:maximumElevationInMeters", 
        "type": "string"
      }, 
      "inhs:instars_Male": {
        "fieldName": "data.idigbio:data.inhs:instars_Male", 
        "type": "string"
      }, 
      "dwc:waterBody": {
        "fieldName": "data.idigbio:data.dwc:waterBody", 
        "type": "string"
      }, 
      "dwc:family": {
        "fieldName": "data.idigbio:data.dwc:family", 
        "type": "string"
      }, 
      "idigbio:associateCondition": {
        "fieldName": "data.idigbio:data.idigbio:associateCondition", 
        "type": "string"
      }, 
      "idigbio:associateAuthor": {
        "fieldName": "data.idigbio:data.idigbio:associateAuthor", 
        "type": "string"
      }, 
      "dwc:identificationReferences": {
        "fieldName": "data.idigbio:data.dwc:identificationReferences", 
        "type": "string"
      }, 
      "symbiota:verbatimScientificName": {
        "fieldName": "data.idigbio:data.symbiota:verbatimScientificName", 
        "type": "string"
      }, 
      "dwc:rights": {
        "fieldName": "data.idigbio:data.dwc:rights", 
        "type": "string"
      }, 
      "dwc:island": {
        "fieldName": "data.idigbio:data.dwc:island", 
        "type": "string"
      }, 
      "dwc:geodeticDatum": {
        "fieldName": "data.idigbio:data.dwc:geodeticDatum", 
        "type": "string"
      }, 
      "dcterms:bibliographicCitation": {
        "fieldName": "data.idigbio:data.dcterms:bibliographicCitation", 
        "type": "string"
      }, 
      "dwc:nomenclaturalCode": {
        "fieldName": "data.idigbio:data.dwc:nomenclaturalCode", 
        "type": "string"
      }, 
      "dcterms:type": {
        "fieldName": "data.idigbio:data.dcterms:type", 
        "type": "string"
      }, 
      "inhs:vouchered": {
        "fieldName": "data.idigbio:data.inhs:vouchered", 
        "type": "string"
      }, 
      "idigbio:associateCommonName": {
        "fieldName": "data.idigbio:data.idigbio:associateCommonName", 
        "type": "string"
      }, 
      "dwc:earliestEpochOrLowestSeries": {
        "fieldName": "data.idigbio:data.dwc:earliestEpochOrLowestSeries", 
        "type": "string"
      }, 
      "fcc:datePicked": {
        "fieldName": "data.idigbio:data.fcc:datePicked", 
        "type": "string"
      }, 
      "dwc:namePublishedIn": {
        "fieldName": "data.idigbio:data.dwc:namePublishedIn", 
        "type": "string"
      }, 
      "dwc:verbatimCoordinateSystem": {
        "fieldName": "data.idigbio:data.dwc:verbatimCoordinateSystem", 
        "type": "string"
      }, 
      "dwc:coordinateUncertaintyInMeters": {
        "fieldName": "data.idigbio:data.dwc:coordinateUncertaintyInMeters", 
        "type": "string"
      }, 
      "dwc:day": {
        "fieldName": "data.idigbio:data.dwc:day", 
        "type": "string"
      }, 
      "dwc:lithostratigraphicTerms": {
        "fieldName": "data.idigbio:data.dwc:lithostratigraphicTerms", 
        "type": "string"
      }, 
      "dwc:identificationRemarks": {
        "fieldName": "data.idigbio:data.dwc:identificationRemarks", 
        "type": "string"
      }, 
      "dwc:verbatimTaxonRank": {
        "fieldName": "data.idigbio:data.dwc:verbatimTaxonRank", 
        "type": "string"
      }, 
      "dwc:individualID": {
        "fieldName": "data.idigbio:data.dwc:individualID", 
        "type": "string"
      }, 
      "dwc:latestPeriodOrHighestSystem": {
        "fieldName": "data.idigbio:data.dwc:latestPeriodOrHighestSystem", 
        "type": "string"
      }, 
      "idigbio:determinationHistory": {
        "fieldName": "data.idigbio:data.idigbio:determinationHistory", 
        "type": "string"
      }, 
      "dwc:recordedBy": {
        "fieldName": "data.idigbio:data.dwc:recordedBy", 
        "type": "string"
      }, 
      "dwc:order": {
        "fieldName": "data.idigbio:data.dwc:order", 
        "type": "string"
      }, 
      "dcterms:references": {
        "fieldName": "data.idigbio:data.dcterms:references", 
        "type": "string"
      }, 
      "dwc:islandGroup": {
        "fieldName": "data.idigbio:data.dwc:islandGroup", 
        "type": "string"
      }, 
      "dcterms:accessRights": {
        "fieldName": "data.idigbio:data.dcterms:accessRights", 
        "type": "string"
      }, 
      "dwc:group": {
        "fieldName": "data.idigbio:data.dwc:group", 
        "type": "string"
      }, 
      "dwc:dateIdentified": {
        "fieldName": "data.idigbio:data.dwc:dateIdentified", 
        "type": "string"
      }, 
      "idigbio:associatedFamily": {
        "fieldName": "data.idigbio:data.idigbio:associatedFamily", 
        "type": "string"
      }, 
      "dwc:informationWithheld": {
        "fieldName": "data.idigbio:data.dwc:informationWithheld", 
        "type": "string"
      }, 
      "dwc:scientificNameID": {
        "fieldName": "data.idigbio:data.dwc:scientificNameID", 
        "type": "string"
      }, 
      "dwc:verbatimElevation": {
        "fieldName": "data.idigbio:data.dwc:verbatimElevation", 
        "type": "string"
      }, 
      "dcterms:rightsHolder": {
        "fieldName": "data.idigbio:data.dcterms:rightsHolder", 
        "type": "string"
      }, 
      "dwc:establishmentMeans": {
        "fieldName": "data.idigbio:data.dwc:establishmentMeans", 
        "type": "string"
      }, 
      "dwc:taxonID": {
        "fieldName": "data.idigbio:data.dwc:taxonID", 
        "type": "string"
      }, 
      "contacts": {
        "first_name": {
          "fieldName": "data.idigbio:data.contacts.first_name", 
          "type": "string"
        }, 
        "last_name": {
          "fieldName": "data.idigbio:data.contacts.last_name", 
          "type": "string"
        }, 
        "role": {
          "fieldName": "data.idigbio:data.contacts.role", 
          "type": "string"
        }, 
        "email": {
          "fieldName": "data.idigbio:data.contacts.email", 
          "type": "string"
        }
      }, 
      "dwc:maximumDepthInMeters": {
        "fieldName": "data.idigbio:data.dwc:maximumDepthInMeters", 
        "type": "string"
      }, 
      "inhs:live": {
        "fieldName": "data.idigbio:data.inhs:live", 
        "type": "string"
      }, 
      "dwc:typeStatus": {
        "fieldName": "data.idigbio:data.dwc:typeStatus", 
        "type": "string"
      }, 
      "dwc:verbatimLatitude": {
        "fieldName": "data.idigbio:data.dwc:verbatimLatitude", 
        "type": "string"
      }, 
      "dwc:occurrenceStatus": {
        "fieldName": "data.idigbio:data.dwc:occurrenceStatus", 
        "type": "string"
      }, 
      "fcc:subfamily": {
        "fieldName": "data.idigbio:data.fcc:subfamily", 
        "type": "string"
      }, 
      "dwc:locationID": {
        "fieldName": "data.idigbio:data.dwc:locationID", 
        "type": "string"
      }, 
      "dwc:basisOfRecord": {
        "fieldName": "data.idigbio:data.dwc:basisOfRecord", 
        "type": "string"
      }, 
      "dwc:taxonRemarks": {
        "fieldName": "data.idigbio:data.dwc:taxonRemarks", 
        "type": "string"
      }, 
      "dc:rights": {
        "fieldName": "data.idigbio:data.dc:rights", 
        "type": "string"
      }, 
      "dwc:latestEpochOrHighestSeries": {
        "fieldName": "data.idigbio:data.dwc:latestEpochOrHighestSeries", 
        "type": "string"
      }, 
      "dwc:dynamicProperties": {
        "fieldName": "data.idigbio:data.dwc:dynamicProperties", 
        "type": "string"
      }, 
      "inhs:relic": {
        "fieldName": "data.idigbio:data.inhs:relic", 
        "type": "string"
      }, 
      "dwc:municipality": {
        "fieldName": "data.idigbio:data.dwc:municipality", 
        "type": "string"
      }, 
      "dwc:previousIdentifications": {
        "fieldName": "data.idigbio:data.dwc:previousIdentifications", 
        "type": "string"
      }, 
      "dwc:latestAgeOrHighestStage": {
        "fieldName": "data.idigbio:data.dwc:latestAgeOrHighestStage", 
        "type": "string"
      }, 
      "dwc:lowestBiostratigraphicZone": {
        "fieldName": "data.idigbio:data.dwc:lowestBiostratigraphicZone", 
        "type": "string"
      }, 
      "dwc:vernacularName": {
        "fieldName": "data.idigbio:data.dwc:vernacularName", 
        "type": "string"
      }, 
      "dwc:fieldNotes": {
        "fieldName": "data.idigbio:data.dwc:fieldNotes", 
        "type": "string"
      }, 
      "dwc:institutionCode": {
        "fieldName": "data.idigbio:data.dwc:institutionCode", 
        "type": "string"
      }, 
      "dwc:samplingEffort": {
        "fieldName": "data.idigbio:data.dwc:samplingEffort", 
        "type": "string"
      }, 
      "dwc:class": {
        "fieldName": "data.idigbio:data.dwc:class", 
        "type": "string"
      }, 
      "http://rs.tdwg.org/dwc/terms/MeasurementOrFact": {
        "coreid": {
          "fieldName": "data.idigbio:data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.coreid", 
          "type": "string"
        }, 
        "dwc:measurementRemarks": {
          "fieldName": "data.idigbio:data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementRemarks", 
          "type": "string"
        }, 
        "dwc:measurementValue": {
          "fieldName": "data.idigbio:data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementValue", 
          "type": "string"
        }, 
        "dwc:measurementType": {
          "fieldName": "data.idigbio:data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementType", 
          "type": "string"
        }, 
        "dwc:measurementUnit": {
          "fieldName": "data.idigbio:data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementUnit", 
          "type": "string"
        }
      }, 
      "inhs:formII_males": {
        "fieldName": "data.idigbio:data.inhs:formII_males", 
        "type": "string"
      }, 
      "dwc:member": {
        "fieldName": "data.idigbio:data.dwc:member", 
        "type": "string"
      }, 
      "collection_name": {
        "fieldName": "data.idigbio:data.collection_name", 
        "type": "string"
      }, 
      "dwc:minimumDepthInMeters": {
        "fieldName": "data.idigbio:data.dwc:minimumDepthInMeters", 
        "type": "string"
      }, 
      "dwc:verbatimLocality": {
        "fieldName": "data.idigbio:data.dwc:verbatimLocality", 
        "type": "string"
      }, 
      "ingest": {
        "fieldName": "data.idigbio:data.ingest", 
        "type": "boolean"
      }, 
      "idigbio:associateNotes": {
        "fieldName": "data.idigbio:data.idigbio:associateNotes", 
        "type": "string"
      }, 
      "dwc:phylum": {
        "fieldName": "data.idigbio:data.dwc:phylum", 
        "type": "string"
      }, 
      "dcterms:rights": {
        "fieldName": "data.idigbio:data.dcterms:rights", 
        "type": "string"
      }, 
      "symbiotaverbatimScientificName": {
        "fieldName": "data.idigbio:data.symbiotaverbatimScientificName", 
        "type": "string"
      }, 
      "dwc:relatedResourceID": {
        "fieldName": "data.idigbio:data.dwc:relatedResourceID", 
        "type": "string"
      }, 
      "dwc:minimumElevationInMeters": {
        "fieldName": "data.idigbio:data.dwc:minimumElevationInMeters", 
        "type": "string"
      }, 
      "dwc:associatedTaxa": {
        "fieldName": "data.idigbio:data.dwc:associatedTaxa", 
        "type": "string"
      }, 
      "data_rights": {
        "fieldName": "data.idigbio:data.data_rights", 
        "type": "string"
      }, 
      "dwc:samplingProtocol": {
        "fieldName": "data.idigbio:data.dwc:samplingProtocol", 
        "type": "string"
      }, 
      "dwc:originalNameUsage": {
        "fieldName": "data.idigbio:data.dwc:originalNameUsage", 
        "type": "string"
      }, 
      "dwc:startDayOfYear": {
        "fieldName": "data.idigbio:data.dwc:startDayOfYear", 
        "type": "string"
      }, 
      "dwc:verbatimCoordinates": {
        "fieldName": "data.idigbio:data.dwc:verbatimCoordinates", 
        "type": "string"
      }, 
      "idigbio:substrate": {
        "fieldName": "data.idigbio:data.idigbio:substrate", 
        "type": "string"
      }, 
      "dwc:georeferencedDate": {
        "fieldName": "data.idigbio:data.dwc:georeferencedDate", 
        "type": "string"
      }, 
      "inhs:formII_females": {
        "fieldName": "data.idigbio:data.inhs:formII_females", 
        "type": "string"
      }, 
      "dwc:habitat": {
        "fieldName": "data.idigbio:data.dwc:habitat", 
        "type": "string"
      }, 
      "dwc:scientificNameAuthorship": {
        "fieldName": "data.idigbio:data.dwc:scientificNameAuthorship", 
        "type": "string"
      }, 
      "dwc:occurrenceID": {
        "fieldName": "data.idigbio:data.dwc:occurrenceID", 
        "type": "string"
      }, 
      "dwc:associatedMedia": {
        "fieldName": "data.idigbio:data.dwc:associatedMedia", 
        "type": "string"
      }, 
      "dwc:dataGeneralizations": {
        "fieldName": "data.idigbio:data.dwc:dataGeneralizations", 
        "type": "string"
      }, 
      "inhs:location_RiverMile": {
        "fieldName": "data.idigbio:data.inhs:location_RiverMile", 
        "type": "string"
      }, 
      "dwc:namePublishedInID": {
        "fieldName": "data.idigbio:data.dwc:namePublishedInID", 
        "type": "string"
      }, 
      "inhs:location_Stream": {
        "fieldName": "data.idigbio:data.inhs:location_Stream", 
        "type": "string"
      }, 
      "idigbio:associateDeterminedBy": {
        "fieldName": "data.idigbio:data.idigbio:associateDeterminedBy", 
        "type": "string"
      }, 
      "dwc:earliestPeriodOrLowestSystem": {
        "fieldName": "data.idigbio:data.dwc:earliestPeriodOrLowestSystem", 
        "type": "string"
      }, 
      "dwc:subgenus": {
        "fieldName": "data.idigbio:data.dwc:subgenus", 
        "type": "string"
      }, 
      "dwc:decimalLatitude": {
        "fieldName": "data.idigbio:data.dwc:decimalLatitude", 
        "type": "string"
      }, 
      "idigbio:hostFamily": {
        "fieldName": "data.idigbio:data.idigbio:hostFamily", 
        "type": "string"
      }, 
      "dwc:georeferenceRemarks": {
        "fieldName": "data.idigbio:data.dwc:georeferenceRemarks", 
        "type": "string"
      }, 
      "dwc:occurrenceRemarks": {
        "fieldName": "data.idigbio:data.dwc:occurrenceRemarks", 
        "type": "string"
      }, 
      "row number": {
        "fieldName": "data.idigbio:data.row number", 
        "type": "string"
      }, 
      "dwc:preparations": {
        "fieldName": "data.idigbio:data.dwc:preparations", 
        "type": "string"
      }, 
      "dwc:identificationVerificationStatus": {
        "fieldName": "data.idigbio:data.dwc:identificationVerificationStatus", 
        "type": "string"
      }, 
      "idigbio:subfamily": {
        "fieldName": "data.idigbio:data.idigbio:subfamily", 
        "type": "string"
      }, 
      "idigbio:preparationCount": {
        "fieldName": "data.idigbio:data.idigbio:preparationCount", 
        "type": "string"
      }, 
      "fcc:pickedBy": {
        "fieldName": "data.idigbio:data.fcc:pickedBy", 
        "type": "string"
      }, 
      "dwc:eventRemarks": {
        "fieldName": "data.idigbio:data.dwc:eventRemarks", 
        "type": "string"
      }, 
      "dwc:VerbatimEventDate": {
        "fieldName": "data.idigbio:data.dwc:VerbatimEventDate", 
        "type": "string"
      }, 
      "dwc:associatedReferences": {
        "fieldName": "data.idigbio:data.dwc:associatedReferences", 
        "type": "string"
      }, 
      "dwc:higherGeographyID": {
        "fieldName": "data.idigbio:data.dwc:higherGeographyID", 
        "type": "string"
      }, 
      "link": {
        "fieldName": "data.idigbio:data.link", 
        "type": "string"
      }, 
      "idigbio:endangeredStatus": {
        "fieldName": "data.idigbio:data.idigbio:endangeredStatus", 
        "type": "string"
      }, 
      "dwc:locationAccordingTo": {
        "fieldName": "data.idigbio:data.dwc:locationAccordingTo", 
        "type": "string"
      }, 
      "dwc:georeferenceSources": {
        "fieldName": "data.idigbio:data.dwc:georeferenceSources", 
        "type": "string"
      }, 
      "dwc:associatedSequences": {
        "fieldName": "data.idigbio:data.dwc:associatedSequences", 
        "type": "string"
      }, 
      "dwc:formation": {
        "fieldName": "data.idigbio:data.dwc:formation", 
        "type": "string"
      }, 
      "dwc:higherClassification": {
        "fieldName": "data.idigbio:data.dwc:higherClassification", 
        "type": "string"
      }, 
      "dwc:catalogNumber": {
        "fieldName": "data.idigbio:data.dwc:catalogNumber", 
        "type": "string"
      }, 
      "dwc:verbatimSRS": {
        "fieldName": "data.idigbio:data.dwc:verbatimSRS", 
        "type": "string"
      }, 
      "dwc:Identification": {
        "dwc:identificationRemarks": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:identificationRemarks", 
          "type": "string"
        }, 
        "dwc:identifiedBy": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:identifiedBy", 
          "type": "string"
        }, 
        "dwc:taxonRank": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:taxonRank", 
          "type": "string"
        }, 
        "dwc:specificEpithet": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:specificEpithet", 
          "type": "string"
        }, 
        "dwc:identificationReferences": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:identificationReferences", 
          "type": "string"
        }, 
        "idigbio:recordId": {
          "fieldName": "data.idigbio:data.dwc:Identification.idigbio:recordId", 
          "type": "string"
        }, 
        "dwc:infraspecificEpithet": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:infraspecificEpithet", 
          "type": "string"
        }, 
        "coreid": {
          "fieldName": "data.idigbio:data.dwc:Identification.coreid", 
          "type": "string"
        }, 
        "dwc:scientificNameAuthorship": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:scientificNameAuthorship", 
          "type": "string"
        }, 
        "dwc:dateIdentified": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:dateIdentified", 
          "type": "string"
        }, 
        "dwc:genus": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:genus", 
          "type": "string"
        }, 
        "dwc:scientificName": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:scientificName", 
          "type": "string"
        }, 
        "dwc:identificationQualifier": {
          "fieldName": "data.idigbio:data.dwc:Identification.dwc:identificationQualifier", 
          "type": "string"
        }
      }, 
      "dwc:higherGeography": {
        "fieldName": "data.idigbio:data.dwc:higherGeography", 
        "type": "string"
      }, 
      "dwc:individualCount": {
        "fieldName": "data.idigbio:data.dwc:individualCount", 
        "type": "string"
      }, 
      "dwc:decimalLongitude": {
        "fieldName": "data.idigbio:data.dwc:decimalLongitude", 
        "type": "string"
      }, 
      "dwc:datasetName": {
        "fieldName": "data.idigbio:data.dwc:datasetName", 
        "type": "string"
      }, 
      "dwc:month": {
        "fieldName": "data.idigbio:data.dwc:month", 
        "type": "string"
      }, 
      "dwc:georeferencedBy": {
        "fieldName": "data.idigbio:data.dwc:georeferencedBy", 
        "type": "string"
      }, 
      "dwc:eventTime": {
        "fieldName": "data.idigbio:data.dwc:eventTime", 
        "type": "string"
      }, 
      "dwc:identificationQualifier": {
        "fieldName": "data.idigbio:data.dwc:identificationQualifier", 
        "type": "string"
      }, 
      "idigbio:associateRelationship": {
        "fieldName": "data.idigbio:data.idigbio:associateRelationship", 
        "type": "string"
      }, 
      "dwc:behavior": {
        "fieldName": "data.idigbio:data.dwc:behavior", 
        "type": "string"
      }, 
      "dwc:specificEpithet": {
        "fieldName": "data.idigbio:data.dwc:specificEpithet", 
        "type": "string"
      }, 
      "dwc:countryCode": {
        "fieldName": "data.idigbio:data.dwc:countryCode", 
        "type": "string"
      }, 
      "idigbio:associateIdentifier": {
        "fieldName": "data.idigbio:data.idigbio:associateIdentifier", 
        "type": "string"
      }, 
      "dwc:kingdom": {
        "fieldName": "data.idigbio:data.dwc:kingdom", 
        "type": "string"
      }, 
      "idigbio:recordID": {
        "fieldName": "data.idigbio:data.idigbio:recordID", 
        "type": "string"
      }, 
      "dwc:fieldNumber": {
        "fieldName": "data.idigbio:data.dwc:fieldNumber", 
        "type": "string"
      }, 
      "dwc:coordinatePrecision": {
        "fieldName": "data.idigbio:data.dwc:coordinatePrecision", 
        "type": "string"
      }, 
      "inhs:juv_males": {
        "fieldName": "data.idigbio:data.inhs:juv_males", 
        "type": "string"
      }, 
      "inhs:juv_undetermined": {
        "fieldName": "data.idigbio:data.inhs:juv_undetermined", 
        "type": "string"
      }, 
      "dcterms:language": {
        "fieldName": "data.idigbio:data.dcterms:language", 
        "type": "string"
      }, 
      "id": {
        "fieldName": "data.idigbio:data.id", 
        "type": "string"
      }, 
      "dwc:stateProvince": {
        "fieldName": "data.idigbio:data.dwc:stateProvince", 
        "type": "string"
      }, 
      "dwc:eventDate": {
        "fieldName": "data.idigbio:data.dwc:eventDate", 
        "type": "string"
      }, 
      "inhs:total_females": {
        "fieldName": "data.idigbio:data.inhs:total_females", 
        "type": "string"
      }, 
      "dwc:collectionID": {
        "fieldName": "data.idigbio:data.dwc:collectionID", 
        "type": "string"
      }, 
      "idigbio:recordId": {
        "fieldName": "data.idigbio:data.idigbio:recordId", 
        "type": "string"
      }, 
      "dwc:collectionCode": {
        "fieldName": "data.idigbio:data.dwc:collectionCode", 
        "type": "string"
      }, 
      "dwc:nameAccordingTo": {
        "fieldName": "data.idigbio:data.dwc:nameAccordingTo", 
        "type": "string"
      }, 
      "idigbio:barcodeValue": {
        "fieldName": "data.idigbio:data.idigbio:barcodeValue", 
        "type": "string"
      }, 
      "dwc:verbatimLongitude": {
        "fieldName": "data.idigbio:data.dwc:verbatimLongitude", 
        "type": "string"
      }, 
      "dwc:georeferenceVerificationStatus": {
        "fieldName": "data.idigbio:data.dwc:georeferenceVerificationStatus", 
        "type": "string"
      }, 
      "dwc:associatedOccurrences": {
        "fieldName": "data.idigbio:data.dwc:associatedOccurrences", 
        "type": "string"
      }, 
      "inhs:formI_males": {
        "fieldName": "data.idigbio:data.inhs:formI_males", 
        "type": "string"
      }, 
      "dwc:recordNumber": {
        "fieldName": "data.idigbio:data.dwc:recordNumber", 
        "type": "string"
      }, 
      "dwc:genus": {
        "fieldName": "data.idigbio:data.dwc:genus", 
        "type": "string"
      }, 
      "dwc:continent": {
        "fieldName": "data.idigbio:data.dwc:continent", 
        "type": "string"
      }, 
      "dwc:sex": {
        "fieldName": "data.idigbio:data.dwc:sex", 
        "type": "string"
      }, 
      "dwc:identifiedBy": {
        "fieldName": "data.idigbio:data.dwc:identifiedBy", 
        "type": "string"
      }, 
      "dwc:disposition": {
        "fieldName": "data.idigbio:data.dwc:disposition", 
        "type": "string"
      }, 
      "collection_description": {
        "fieldName": "data.idigbio:data.collection_description", 
        "type": "string"
      }, 
      "update": {
        "fieldName": "data.idigbio:data.update", 
        "type": "string"
      }, 
      "dwc:preparation": {
        "fieldName": "data.idigbio:data.dwc:preparation", 
        "type": "string"
      }, 
      "dwc:latestEraOrHighestErathem": {
        "fieldName": "data.idigbio:data.dwc:latestEraOrHighestErathem", 
        "type": "string"
      }, 
      "idigbio:associatedRelationship": {
        "fieldName": "data.idigbio:data.idigbio:associatedRelationship", 
        "type": "string"
      }, 
      "dwc:accessRights": {
        "fieldName": "data.idigbio:data.dwc:accessRights", 
        "type": "string"
      }, 
      "dwc:institutionID": {
        "fieldName": "data.idigbio:data.dwc:institutionID", 
        "type": "string"
      }, 
      "dwc:locationRemarks": {
        "fieldName": "data.idigbio:data.dwc:locationRemarks", 
        "type": "string"
      }, 
      "dwc:reproductiveCondition": {
        "fieldName": "data.idigbio:data.dwc:reproductiveCondition", 
        "type": "string"
      }, 
      "dwc:ResourceRelationship": {
        "coreid": {
          "fieldName": "data.idigbio:data.dwc:ResourceRelationship.coreid", 
          "type": "string"
        }, 
        "dwc:relationshipOfResource": {
          "fieldName": "data.idigbio:data.dwc:ResourceRelationship.dwc:relationshipOfResource", 
          "type": "string"
        }, 
        "dwc:scientificName": {
          "fieldName": "data.idigbio:data.dwc:ResourceRelationship.dwc:scientificName", 
          "type": "string"
        }, 
        "dwc:relatedResourceID": {
          "fieldName": "data.idigbio:data.dwc:ResourceRelationship.dwc:relatedResourceID", 
          "type": "string"
        }
      }, 
      "dwc:eventID": {
        "fieldName": "data.idigbio:data.dwc:eventID", 
        "type": "string"
      }, 
      "idigbio:subgenus": {
        "fieldName": "data.idigbio:data.idigbio:subgenus", 
        "type": "string"
      }, 
      "dwc:endDayOfYear": {
        "fieldName": "data.idigbio:data.dwc:endDayOfYear", 
        "type": "string"
      }, 
      "dwc:scientificName": {
        "fieldName": "data.idigbio:data.dwc:scientificName", 
        "type": "string"
      }, 
      "dwc:nomenclaturalStatus": {
        "fieldName": "data.idigbio:data.dwc:nomenclaturalStatus", 
        "type": "string"
      }, 
      "dwc:otherCatalogNumbers": {
        "fieldName": "data.idigbio:data.dwc:otherCatalogNumbers", 
        "type": "string"
      }, 
      "dwc:verbatimEventDate": {
        "fieldName": "data.idigbio:data.dwc:verbatimEventDate", 
        "type": "string"
      }, 
      "dcterms:reference": {
        "fieldName": "data.idigbio:data.dcterms:reference", 
        "type": "string"
      }, 
      "dwc:earliestEraOrLowestErathem": {
        "fieldName": "data.idigbio:data.dwc:earliestEraOrLowestErathem", 
        "type": "string"
      }, 
      "idigbio:preservative": {
        "fieldName": "data.idigbio:data.idigbio:preservative", 
        "type": "string"
      }, 
      "dwc:georeferenceProtocol": {
        "fieldName": "data.idigbio:data.dwc:georeferenceProtocol", 
        "type": "string"
      }, 
      "dcterms:modified": {
        "fieldName": "data.idigbio:data.dcterms:modified", 
        "type": "string"
      }, 
      "fcc:superfamily": {
        "fieldName": "data.idigbio:data.fcc:superfamily", 
        "type": "string"
      }, 
      "dwc:footprintWKT": {
        "fieldName": "data.idigbio:data.dwc:footprintWKT", 
        "type": "string"
      }, 
      "dwc:datasetID": {
        "fieldName": "data.idigbio:data.dwc:datasetID", 
        "type": "string"
      }, 
      "dwc:year": {
        "fieldName": "data.idigbio:data.dwc:year", 
        "type": "string"
      }
    }, 
    "idigbio:etag": {
      "fieldName": "data.idigbio:etag", 
      "type": "string"
    }, 
    "idigbio:recordIds": {
      "fieldName": "data.idigbio:recordIds", 
      "type": "string"
    }, 
    "idigbio:dateModified": {
      "fieldName": "data.idigbio:dateModified", 
      "type": "string"
    }
  }, 
  "class": {
    "fieldName": "class", 
    "type": "string"
  }, 
  "latestageorhigheststage": {
    "fieldName": "latestageorhigheststage", 
    "type": "string"
  }, 
  "occurrenceid": {
    "fieldName": "occurrenceid", 
    "type": "string"
  }, 
  "earliestageorloweststage": {
    "fieldName": "earliestageorloweststage", 
    "type": "string"
  }, 
  "institutionid": {
    "fieldName": "institutionid", 
    "type": "string"
  }, 
  "country": {
    "fieldName": "country", 
    "type": "string"
  }, 
  "dqs": {
    "fieldName": "dqs", 
    "type": "float"
  }, 
  "collectioncode": {
    "fieldName": "collectioncode", 
    "type": "string"
  }, 
  "bed": {
    "fieldName": "bed", 
    "type": "string"
  }, 
  "order": {
    "fieldName": "order", 
    "type": "string"
  }, 
  "latestepochorhighestseries": {
    "fieldName": "latestepochorhighestseries", 
    "type": "string"
  }, 
  "phylum": {
    "fieldName": "phylum", 
    "type": "string"
  }, 
  "fieldnumber": {
    "fieldName": "fieldnumber", 
    "type": "string"
  }, 
  "lithostratigraphicterms": {
    "fieldName": "lithostratigraphicterms", 
    "type": "string"
  }, 
  "aggs": {
    "ic": {
      "terms": {
        "field": {
          "fieldName": "aggs.ic.terms.field", 
          "type": "string"
        }, 
        "size": {
          "fieldName": "aggs.ic.terms.size", 
          "type": "long"
        }
      }, 
      "aggs": {
        "cc": {
          "terms": {
            "field": {
              "fieldName": "aggs.ic.aggs.cc.terms.field", 
              "type": "string"
            }, 
            "size": {
              "fieldName": "aggs.ic.aggs.cc.terms.size", 
              "type": "long"
            }
          }
        }
      }
    }
  }, 
  "verbatimeventdate": {
    "fieldName": "verbatimeventdate", 
    "type": "string"
  }, 
  "scientificname": {
    "fieldName": "scientificname", 
    "type": "string"
  }, 
  "recordids": {
    "fieldName": "recordids", 
    "type": "string"
  }, 
  "genus": {
    "fieldName": "genus", 
    "type": "string"
  }, 
  "eventdate": {
    "fieldName": "eventdate", 
    "type": "string"
  }
} 
```

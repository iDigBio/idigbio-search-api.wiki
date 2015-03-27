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
    GET http://beta-search.idigbio.org/v2/search/?rq={"scientificname": "puma concolor"}&limit=5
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
###Search for a Record by scientific name, using POST (for large query strings)
    POST {0}/v2/search/?limit={limit}
```JSON
{
  "limit": 5
}
```
    POST http://beta-search.idigbio.org/v2/search/?limit=5
```JSON
{
  "rq": {
    "scientificname": "puma concolor"
  }
}
```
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
###Search for Records that have images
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
    GET http://beta-search.idigbio.org/v2/search/?rq={"scientificname": "puma concolor", "hasImage": true}&limit=5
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
### Search for Media Records by record property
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
    GET http://beta-search.idigbio.org/v2/media/?rq={"scientificname": "puma concolor", "hasImage": true}&limit=5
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
    GET http://beta-search.idigbio.org/v2/mapping/?rq={"genus": "acer"}&type=geohash
```JSON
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
```
Example:

[[5.png]]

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
    GET http://beta-search.idigbio.org/v2/mapping/?rq={"genus": "acer"}&type=points
```JSON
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
```
Example:

[[6.png]]

### Create a summary of kingdom and phylum data
    GET {0}/v2/summary/top/basic/?fields={fields}
```JSON
{
  "count": 10, 
  "fields": [
    "kingdom", 
    "phylum"
  ]
}
```
    GET http://beta-search.idigbio.org/v2/summary/top/basic/?fields=["kingdom", "phylum"]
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
### Get the number of Records for a search by scientific name
    GET {0}/v2/summary/count/basic/?rq={rq}
```JSON
{
  "rq": {
    "scientificname": "puma concolor"
  }
}
```
    GET http://beta-search.idigbio.org/v2/summary/count/basic/?rq={"scientificname": "puma concolor"}
```JSON
{
  "itemCount": 1706
}
```
###Get the number of Media Records for a search by record property
    GET {0}/v2/summary/count/media/?rq={rq}
```JSON
{
  "rq": {
    "scientificname": "puma concolor"
  }
}
    GET http://beta-search.idigbio.org/v2/summary/count/media/?rq={"scientificname": "puma concolor"}
```JSON
{
  "itemCount": 1
}
```
### Get the histogram of Collection Dates for a search by record property, for the last 10 years
    GET {0}/v2/summary/datehist/?rq={rq}&fields={fields}&minDate={minDate}
```JSON
{
  "fields": [
    "institutioncode"
  ], 
  "rq": {
    "scientificname": "puma concolor"
  }, 
  "minDate": "2005-01-01"
}
```
    GET http://beta-search.idigbio.org/v2/summary/datehist/?rq={"scientificname": "puma concolor"}&fields=["institutioncode"]&minDate=2005-01-01
```JSON
{
  "dates": {
    "2012-01-01": {
      "itemCount": 82
    }, 
    "2006-01-01": {
      "itemCount": 29
    }, 
    "2010-01-01": {
      "itemCount": 11
    }, 
    "2009-01-01": {
      "itemCount": 17
    }, 
    "2005-01-01": {
      "itemCount": 25
    }, 
    "2007-01-01": {
      "itemCount": 25
    }, 
    "2013-01-01": {
      "itemCount": 16
    }, 
    "2008-01-01": {
      "itemCount": 23
    }, 
    "2011-01-01": {
      "itemCount": 122
    }, 
    "2015-01-01": {
      "itemCount": 2
    }
  }, 
  "itemCount": 1706, 
  "rangeCount": 352
}
```
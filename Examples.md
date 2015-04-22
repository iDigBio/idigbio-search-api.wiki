[//]: # (THIS CONTENT IS AUTO-GENERATED. DO NOT EDIT VIA GITHUB "EDIT PAGE")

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
  "etag": "010537bab9e18e78cd597ae30a94e3a56b22b88a", 
  "data": {
    "dwc:startDayOfYear": "165", 
    "dwc:specificEpithet": "capillifolium", 
    "dwc:county": "Transylvania", 
    "dwc:recordedBy": "Dana & Nancy Griffin, III", 
    "dwc:order": "Sphagnales", 
    "dwc:habitat": "Rhododendron bald with groves of Acer rubrum, A. spicatum, Betula lutea & Prunus pensylvanica, in seepage; on boulder in partial shade", 
    "dwc:occurrenceID": "2157927", 
    "dwc:verbatimElevation": "5820-6130 ft", 
    "dwc:stateProvince": "North Carolina", 
    "dwc:eventDate": "1985-06-14", 
    "dwc:country": "United States", 
    "idigbio:recordId": "urn:uuid:177f3262-ad80-4f27-8759-0406e8cee2e4", 
    "dwc:kingdom": "Plantae", 
    "dwc:occurrenceRemarks": "Rho", 
    "dwc:maximumElevationInMeters": "1868", 
    "dwc:rights": "http://creativecommons.org/licenses/by-nc-sa/3.0/", 
    "dwc:genus": "Sphagnum", 
    "dwc:family": "Sphagnaceae", 
    "dwc:identifiedBy": "Dana Griffin III", 
    "symbiota:verbatimScientificName": "Sphagnum capillifolium var. capillifolium", 
    "dwc:basisOfRecord": "PreservedSpecimen", 
    "dwc:infraspecificEpithet": "capillifolium", 
    "dwc:phylum": "Bryophyta", 
    "dcterms:references": "http://bryophyteportal.org/portal/collections/individual/index.php?occid=2157927", 
    "dwc:locality": "Shining Rock Wilderness, Pisgah Nat'l. Forest. On the Art Loeb Trail to Black Balsam Knob", 
    "dwc:institutionCode": "FLAS", 
    "dwc:taxonRank": "var.", 
    "dwc:class": "Sphagnopsida", 
    "dwc:catalogNumber": "FLAS B59043", 
    "dwc:month": "6", 
    "dwc:associatedTaxa": "Acer rubrum, A. spicatum, Betula lutea, Prunus pensylvanica", 
    "dwc:verbatimEventDate": "14 June 1985", 
    "dwc:recordNumber": "401", 
    "dwc:minimumElevationInMeters": "1774", 
    "dcterms:modified": "2014-10-14 01:07:30", 
    "dwc:scientificName": "Sphagnum capillifolium var. capillifolium", 
    "dwc:day": "14", 
    "dwc:year": "1985"
  }, 
  "uuid": "1db58713-1c7f-4838-802d-be784e444c4a", 
  "indexTerms": {
    "family": "sphagnaceae", 
    "recordset": "fccc3c1d-d9df-4ffd-b7e1-1b9eb11f95b1", 
    "stateprovince": "north carolina", 
    "county": "transylvania", 
    "phylum": "bryophyta", 
    "catalognumber": "flas b59043", 
    "collector": "dana & nancy griffin, iii", 
    "continent": "north america", 
    "uuid": "1db58713-1c7f-4838-802d-be784e444c4a", 
    "countrycode": "usa", 
    "dqs": 0.32142857142857145, 
    "specificepithet": "capillifolium", 
    "institutioncode": "flas", 
    "mediarecords": [
      "d09ffb61-b3db-47de-a094-f2c9be1dc944"
    ], 
    "class": "sphagnopsida", 
    "datecollected": "1985-06-14T00:00:00+00:00", 
    "etag": "010537bab9e18e78cd597ae30a94e3a56b22b88a", 
    "recordnumber": "401", 
    "minelevation": 1774, 
    "hasImage": true, 
    "kingdom": "plantae", 
    "maxelevation": 1868, 
    "scientificname": "sphagnum capillifolium var. capillifolium", 
    "locality": "shining rock wilderness, pisgah nat'l. forest. on the art loeb trail to black balsam knob", 
    "datemodified": "2014-11-07T16:20:17.588000+00:00", 
    "occurrenceid": "2157927", 
    "country": "united states", 
    "basisofrecord": "preservedspecimen", 
    "infraspecificepithet": "capillifolium", 
    "order": "sphagnales", 
    "flags": [
      "dwc_country_replaced", 
      "dwc_kingdom_replaced", 
      "dwc_order_replaced", 
      "dwc_stateprovince_replaced", 
      "dwc_continent_added", 
      "idigbio_isocountrycode_added", 
      "dwc_phylum_replaced", 
      "dwc_class_replaced"
    ], 
    "verbatimeventdate": "14 june 1985", 
    "recordids": [
      "urn:uuid:177f3262-ad80-4f27-8759-0406e8cee2e4"
    ], 
    "genus": "sphagnum", 
    "eventdate": "1985-06-14"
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
  "lastModified": "2015-04-14T21:25:27.990Z", 
  "itemCount": 1737, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "d7af11977f2a7d6d9b692db9ef497e73c1e5772d", 
      "data": {
        "dwc:startDayOfYear": "102", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H. (Van Goebel)", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-298", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:5-298", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1968-04-11", 
        "dwc:endDayOfYear": "102", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:5-298", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSIN MID", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "See site 22 for Dry Cave references.", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "5-298", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "4", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSIN MID", 
        "dwc:preparations": "MC I R", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "11", 
        "dwc:year": "1968"
      }, 
      "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "5-298", 
        "collector": "harris, arthur h. (van goebel)", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1968-04-11T00:00:00+00:00", 
        "etag": "d7af11977f2a7d6d9b692db9ef497e73c1e5772d", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:46:15.130000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:5-298", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-298"
        ], 
        "genus": "puma", 
        "eventdate": "1968-04-11"
      }
    }, 
    {
      "etag": "867973b96a68f53ab5a26d2e8d3d2290b92e2aaf", 
      "data": {
        "dwc:startDayOfYear": "118", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=26-1340", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:26-1340", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1973-04-28", 
        "dwc:endDayOfYear": "118", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:26-1340", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSINAN MID", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Room of the Vanishing Floor, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "See site 22 for Dry Cave references.", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "26-1340", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "4", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Room of the Vanishing Floor, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSINAN MID", 
        "dwc:preparations": "Metacarpal.", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "28", 
        "dwc:year": "1973"
      }, 
      "uuid": "54933ae4-e9ba-4824-bfac-a40c91428cd2", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "26-1340", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | eddy | room of the vanishing floor, dry cave; pecos river", 
        "uuid": "54933ae4-e9ba-4824-bfac-a40c91428cd2", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1973-04-28T00:00:00+00:00", 
        "etag": "867973b96a68f53ab5a26d2e8d3d2290b92e2aaf", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "room of the vanishing floor, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:47:09.307000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:26-1340", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan mid", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:26-1340"
        ], 
        "genus": "puma", 
        "eventdate": "1973-04-28"
      }
    }, 
    {
      "etag": "c23a547ca9c2f4b54fc088f11b5c5158108f4299", 
      "data": {
        "dwc:startDayOfYear": "158", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=22-280", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:22-280", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:eventDate": "1971-06-07", 
        "dwc:endDayOfYear": "158", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:22-280", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSINAN MID/LATE", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Animal Fair, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:taxonRank": "species", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "22-280", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "6", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Animal Fair, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSINAN MID/LATE", 
        "dwc:preparations": "Proximal L femur.", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "7", 
        "dwc:year": "1971"
      }, 
      "uuid": "fd526fd7-d6ac-43da-bc2a-8f236dfc12b7", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan mid/late", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "22-280", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | eddy | animal fair, dry cave; pecos river", 
        "uuid": "fd526fd7-d6ac-43da-bc2a-8f236dfc12b7", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1971-06-07T00:00:00+00:00", 
        "etag": "c23a547ca9c2f4b54fc088f11b5c5158108f4299", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "animal fair, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:52:57.709000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:22-280", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan mid/late", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:22-280"
        ], 
        "genus": "puma", 
        "eventdate": "1971-06-07"
      }
    }, 
    {
      "etag": "7666d9497f221ebf3fe021415d79bb6ce72bcaa8", 
      "data": {
        "dwc:startDayOfYear": "343", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5689-2-001", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:5689-2.001", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1545 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1983-12-09", 
        "dwc:endDayOfYear": "343", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:5689-2.001", 
        "dwc:county": "Hidalgo", 
        "dwc:occurrenceRemarks": "ORIGINAL AHH ID WAS ? PANTHERA ONCA.", 
        "dwc:maximumElevationInMeters": "1545", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSINAN/HOLOCENE", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "U-Bar Cave, LA 5689; Internal - Playas Valley", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "Apparently ownership transferred to BLM. With transfer to BLM, am reverting to straight cataloging system rather than MNM system except where grid.specimen number already established under one of my field number. This starts with cat. no. 172.  Grid syste", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "5689-2.001", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | Hidalgo |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "12", 
        "dwc:verbatimLocality": "USA | NM | Hidalgo | U-Bar Cave, LA 5689; Internal - Playas Valley", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSINAN/HOLOCENE", 
        "dwc:preparations": "p/4.", 
        "dwc:minimumElevationInMeters": "1545", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "9", 
        "dwc:year": "1983"
      }, 
      "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan/holocene", 
        "county": "hidalgo", 
        "phylum": "chordata", 
        "catalognumber": "5689-2.001", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | hidalgo | u-bar cave, la 5689; internal - playas valley", 
        "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1983-12-09T00:00:00+00:00", 
        "etag": "7666d9497f221ebf3fe021415d79bb6ce72bcaa8", 
        "minelevation": 1545, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1545, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "u-bar cave, la 5689; internal - playas valley", 
        "datemodified": "2015-03-10T20:50:36.837000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:5689-2.001", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan/holocene", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5689-2.001"
        ], 
        "genus": "puma", 
        "eventdate": "1983-12-09"
      }
    }, 
    {
      "etag": "a20196edc164bc317b67192fe96e8cda3b360d7b", 
      "data": {
        "dwc:startDayOfYear": "177", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Wingo, Ed M.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-217", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:5-217", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1970-06-26", 
        "dwc:endDayOfYear": "177", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:5-217", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSIN MID", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "See site 22 for Dry Cave references.", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "5-217", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "6", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSIN MID", 
        "dwc:preparations": "Distal end fibula.", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "26", 
        "dwc:year": "1970"
      }, 
      "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "5-217", 
        "collector": "wingo, ed m.", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1970-06-26T00:00:00+00:00", 
        "etag": "a20196edc164bc317b67192fe96e8cda3b360d7b", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:48:20.824000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:5-217", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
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
  "lastModified": "2015-04-14T21:25:27.990Z", 
  "itemCount": 1737, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "d7af11977f2a7d6d9b692db9ef497e73c1e5772d", 
      "data": {
        "dwc:startDayOfYear": "102", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H. (Van Goebel)", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-298", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:5-298", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1968-04-11", 
        "dwc:endDayOfYear": "102", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:5-298", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSIN MID", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "See site 22 for Dry Cave references.", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "5-298", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "4", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSIN MID", 
        "dwc:preparations": "MC I R", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "11", 
        "dwc:year": "1968"
      }, 
      "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "5-298", 
        "collector": "harris, arthur h. (van goebel)", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "bc5510a4-4cc5-4731-a023-8827fdf58e61", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1968-04-11T00:00:00+00:00", 
        "etag": "d7af11977f2a7d6d9b692db9ef497e73c1e5772d", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:46:15.130000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:5-298", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-298"
        ], 
        "genus": "puma", 
        "eventdate": "1968-04-11"
      }
    }, 
    {
      "etag": "867973b96a68f53ab5a26d2e8d3d2290b92e2aaf", 
      "data": {
        "dwc:startDayOfYear": "118", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=26-1340", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:26-1340", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1973-04-28", 
        "dwc:endDayOfYear": "118", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:26-1340", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSINAN MID", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Room of the Vanishing Floor, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "See site 22 for Dry Cave references.", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "26-1340", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "4", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Room of the Vanishing Floor, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSINAN MID", 
        "dwc:preparations": "Metacarpal.", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "28", 
        "dwc:year": "1973"
      }, 
      "uuid": "54933ae4-e9ba-4824-bfac-a40c91428cd2", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "26-1340", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | eddy | room of the vanishing floor, dry cave; pecos river", 
        "uuid": "54933ae4-e9ba-4824-bfac-a40c91428cd2", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1973-04-28T00:00:00+00:00", 
        "etag": "867973b96a68f53ab5a26d2e8d3d2290b92e2aaf", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "room of the vanishing floor, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:47:09.307000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:26-1340", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan mid", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:26-1340"
        ], 
        "genus": "puma", 
        "eventdate": "1973-04-28"
      }
    }, 
    {
      "etag": "a20196edc164bc317b67192fe96e8cda3b360d7b", 
      "data": {
        "dwc:startDayOfYear": "177", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Wingo, Ed M.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5-217", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:5-217", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1970-06-26", 
        "dwc:endDayOfYear": "177", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:5-217", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSIN MID", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "See site 22 for Dry Cave references.", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "5-217", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "6", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Sabertooth Camel Maze, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSIN MID", 
        "dwc:preparations": "Distal end fibula.", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "26", 
        "dwc:year": "1970"
      }, 
      "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsin mid", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "5-217", 
        "collector": "wingo, ed m.", 
        "verbatimlocality": "usa | nm | eddy | sabertooth camel maze, dry cave; pecos river", 
        "uuid": "ad73365f-a564-4231-89cf-29645503cc9b", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1970-06-26T00:00:00+00:00", 
        "etag": "a20196edc164bc317b67192fe96e8cda3b360d7b", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "sabertooth camel maze, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:48:20.824000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:5-217", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsin mid", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5-217"
        ], 
        "genus": "puma", 
        "eventdate": "1970-06-26"
      }
    }, 
    {
      "etag": "c23a547ca9c2f4b54fc088f11b5c5158108f4299", 
      "data": {
        "dwc:startDayOfYear": "158", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=22-280", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:22-280", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1280 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:eventDate": "1971-06-07", 
        "dwc:endDayOfYear": "158", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:22-280", 
        "dwc:county": "Eddy", 
        "dwc:maximumElevationInMeters": "1280", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSINAN MID/LATE", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "Animal Fair, Dry Cave; Pecos River", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:taxonRank": "species", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "22-280", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | EDDY |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "6", 
        "dwc:verbatimLocality": "USA | NM | Eddy | Animal Fair, Dry Cave; Pecos River", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSINAN MID/LATE", 
        "dwc:preparations": "Proximal L femur.", 
        "dwc:minimumElevationInMeters": "1280", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "7", 
        "dwc:year": "1971"
      }, 
      "uuid": "fd526fd7-d6ac-43da-bc2a-8f236dfc12b7", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan mid/late", 
        "county": "eddy", 
        "phylum": "chordata", 
        "catalognumber": "22-280", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | eddy | animal fair, dry cave; pecos river", 
        "uuid": "fd526fd7-d6ac-43da-bc2a-8f236dfc12b7", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1971-06-07T00:00:00+00:00", 
        "etag": "c23a547ca9c2f4b54fc088f11b5c5158108f4299", 
        "minelevation": 1280, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1280, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "animal fair, dry cave; pecos river", 
        "datemodified": "2015-03-10T20:52:57.709000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:22-280", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan mid/late", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:22-280"
        ], 
        "genus": "puma", 
        "eventdate": "1971-06-07"
      }
    }, 
    {
      "etag": "7666d9497f221ebf3fe021415d79bb6ce72bcaa8", 
      "data": {
        "dwc:startDayOfYear": "343", 
        "dwc:identifiedBy": "Harris, Arthur H.", 
        "dwc:specificEpithet": "concolor", 
        "dwc:countryCode": "US", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Harris, Arthur H.", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://portal.vertnet.org/o/utep/fossils?id=5689-2-001", 
        "dwc:individualCount": "1", 
        "dwc:occurrenceID": "urn:catalog:UTEP:Fossils:5689-2.001", 
        "dcterms:language": "en", 
        "dwc:verbatimElevation": "1545 M", 
        "dwc:occurrenceStatus": "present", 
        "dwc:establishmentMeans": "native", 
        "dwc:stateProvince": "New Mexico", 
        "dwc:taxonRank": "species", 
        "dwc:eventDate": "1983-12-09", 
        "dwc:endDayOfYear": "343", 
        "dwc:country": "United States", 
        "dwc:collectionCode": "Fossils", 
        "id": "urn:catalog:UTEP:Fossils:5689-2.001", 
        "dwc:county": "Hidalgo", 
        "dwc:occurrenceRemarks": "ORIGINAL AHH ID WAS ? PANTHERA ONCA.", 
        "dwc:maximumElevationInMeters": "1545", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "North America", 
        "dwc:family": "Felidae", 
        "dwc:latestEpochOrHighestSeries": "WISCONSINAN/HOLOCENE", 
        "dwc:class": "Mammalia", 
        "dwc:vernacularName": "Mountain Lion", 
        "dwc:phylum": "Chordata", 
        "dwc:locality": "U-Bar Cave, LA 5689; Internal - Playas Valley", 
        "dwc:institutionID": "http://grbio.org/cool/gq95-3z97", 
        "dwc:institutionCode": "UTEP", 
        "dwc:locationRemarks": "Apparently ownership transferred to BLM. With transfer to BLM, am reverting to straight cataloging system rather than MNM system except where grid.specimen number already established under one of my field number. This starts with cat. no. 172.  Grid syste", 
        "dwc:higherClassification": "Mammalia | Carnivora | Felidae | Felinae | Puma", 
        "dwc:catalogNumber": "5689-2.001", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "| USA | NM | Hidalgo |  |  |  |", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:month": "12", 
        "dwc:verbatimLocality": "USA | NM | Hidalgo | U-Bar Cave, LA 5689; Internal - Playas Valley", 
        "dwc:earliestEpochOrLowestSeries": "WISCONSINAN/HOLOCENE", 
        "dwc:preparations": "p/4.", 
        "dwc:minimumElevationInMeters": "1545", 
        "dcterms:modified": "2015-02-20", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:day": "9", 
        "dwc:year": "1983"
      }, 
      "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "15b5a0a1-3883-4789-a351-294f00282137", 
        "stateprovince": "new mexico", 
        "earliestepochorlowestseries": "wisconsinan/holocene", 
        "county": "hidalgo", 
        "phylum": "chordata", 
        "catalognumber": "5689-2.001", 
        "collector": "harris, arthur h.", 
        "verbatimlocality": "usa | nm | hidalgo | u-bar cave, la 5689; internal - playas valley", 
        "uuid": "e2a14537-432a-43ee-8014-2a8b9d086fb6", 
        "countrycode": "usa", 
        "dqs": 0.4107142857142857, 
        "specificepithet": "concolor", 
        "institutioncode": "utep", 
        "continent": "north america", 
        "datecollected": "1983-12-09T00:00:00+00:00", 
        "etag": "7666d9497f221ebf3fe021415d79bb6ce72bcaa8", 
        "minelevation": 1545, 
        "hasImage": false, 
        "kingdom": "animalia", 
        "maxelevation": 1545, 
        "highertaxon": "mammalia | carnivora | felidae | felinae | puma", 
        "class": "mammalia", 
        "commonname": "mountain lion", 
        "scientificname": "puma concolor", 
        "locality": "u-bar cave, la 5689; internal - playas valley", 
        "datemodified": "2015-03-10T20:50:36.837000+00:00", 
        "occurrenceid": "urn:catalog:utep:fossils:5689-2.001", 
        "institutionid": "http://grbio.org/cool/gq95-3z97", 
        "country": "united states", 
        "basisofrecord": "preservedspecimen", 
        "collectioncode": "fossils", 
        "order": "carnivora", 
        "latestepochorhighestseries": "wisconsinan/holocene", 
        "flags": [
          "dwc_kingdom_replaced", 
          "dwc_order_replaced", 
          "dwc_country_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_continent_replaced", 
          "dwc_class_replaced"
        ], 
        "recordids": [
          "15b5a0a1-3883-4789-a351-294f00282137\\urn:catalog:utep:fossils:5689-2.001"
        ], 
        "genus": "puma", 
        "eventdate": "1983-12-09"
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
  "lastModified": "2015-01-06T18:30:10.855Z", 
  "itemCount": 1, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "5e3ebe884e05e36633bae64e4cbf8d9bd9574a1e", 
      "data": {
        "dcterms:rights": "http://creativecommons.org/publicdomain/zero/1.0/", 
        "dwc:specificEpithet": "concolor", 
        "dwc:individualID": "http://arctos.database.museum/guid/DMNS:Mamm:2390", 
        "dwc:dynamicProperties": "sex=male", 
        "dwc:kingdom": "Animalia", 
        "dwc:recordedBy": "Collector(s): DMNH South American Expedition, John Gordon Ramsay", 
        "dwc:georeferencedDate": "2012-07-08 00:00:00.0", 
        "dwc:order": "Carnivora", 
        "dcterms:references": "http://arctos.database.museum/guid/DMNS:Mamm:2390", 
        "dwc:individualCount": "1", 
        "dwc:locality": "Descalvados", 
        "dwc:occurrenceID": "urn:occurrence:Arctos:DMNS:Mamm:2390:1567886", 
        "dwc:dateIdentified": "1925-11-25", 
        "dwc:month": "11", 
        "dcterms:language": "en", 
        "id": "urn:occurrence:Arctos:DMNS:Mamm:2390:1567886", 
        "dwc:establishmentMeans": "wild caught", 
        "dwc:stateProvince": "Mato Grosso", 
        "dwc:eventDate": "1925-11-25", 
        "dwc:country": "Brazil", 
        "dwc:typeStatus": "voucher of <a href=\"http://arctos.database.museum/name/Puma concolor\">Puma concolor</a>, page 15 in <a href=\"http://arctos.database.museum/publication/10006576\">Miller, FW. 1930</a>", 
        "dwc:collectionCode": "Mammal specimens", 
        "dwc:class": "Mammalia", 
        "dwc:decimalLatitude": "-16.734548", 
        "dwc:georeferenceVerificationStatus": "unverified", 
        "dwc:basisOfRecord": "PreservedSpecimen", 
        "dwc:genus": "Puma", 
        "dwc:continent": "South America", 
        "dwc:family": "Felidae", 
        "dwc:sex": "male", 
        "dwc:identifiedBy": "Frederic Walter Miller", 
        "dwc:identificationVerificationStatus": "legacy", 
        "dwc:previousIdentifications": "<i>Puma concolor</i> (accepted ID) identified by Frederic Walter Miller on 1925-11-25; method: legacy<br><i>Puma concolor</i> identified by Frederic Walter Miller <i>sensu</i> <a href=\"http://arctos.database.museum/publication/10006576\">Miller, FW. 1930</a>; method: field", 
        "dwc:phylum": "Chordata", 
        "dwc:locationAccordingTo": "unknown", 
        "dwc:georeferenceSources": "GeoLocate", 
        "dwc:institutionID": "urn:lsid:biocol.org:col:35013", 
        "dwc:associatedMedia": "http://arctos.database.museum/MediaSearch.cfm?collection_object_id=21869295", 
        "dwc:institutionCode": "DMNS", 
        "dwc:higherClassification": "Animalia; Chordata; Mammalia; Carnivora; Felidae;  (Linnaeus, 1758)", 
        "dwc:catalogNumber": "2390", 
        "dwc:nomenclaturalCode": "ICZN", 
        "dcterms:type": "PhysicalObject", 
        "dwc:higherGeography": "South America, Brazil, Mato Grosso", 
        "dcterms:accessRights": "http://vertnet.org/resources/norms.html", 
        "dwc:decimalLongitude": "-57.751842", 
        "dwc:scientificName": "Puma concolor", 
        "dwc:endDayOfYear": "329", 
        "dwc:otherCatalogNumbers": "collector number=69", 
        "dwc:verbatimLocality": "South America, Brazil, Matto Grosso, Descalvados", 
        "dwc:georeferencedBy": "unknown", 
        "dwc:verbatimEventDate": "25 November 1925", 
        "dwc:recordNumber": "69", 
        "dwc:identificationQualifier": "A", 
        "dwc:georeferenceProtocol": "GeoLocate", 
        "dcterms:modified": "2014-10-21 11:42:01.0", 
        "dwc:coordinateUncertaintyInMeters": "3036", 
        "dwc:day": "25", 
        "dwc:year": "1925"
      }, 
      "uuid": "3ba3aeba-3f20-4172-9a04-88cd4429766e", 
      "indexTerms": {
        "individualcount": 1, 
        "family": "felidae", 
        "recordset": "0e2f3962-e905-48f2-a1c6-19d16e2bd5ba", 
        "stateprovince": "mato grosso", 
        "basisofrecord": "preservedspecimen", 
        "phylum": "chordata", 
        "catalognumber": "2390", 
        "collector": "collector(s): dmnh south american expedition, john gordon ramsay", 
        "verbatimlocality": "south america, brazil, matto grosso, descalvados", 
        "uuid": "3ba3aeba-3f20-4172-9a04-88cd4429766e", 
        "countrycode": "bra", 
        "dqs": 0.375, 
        "specificepithet": "concolor", 
        "institutioncode": "dmns", 
        "mediarecords": [
          "fd8b6d08-8ed7-4423-bb8d-f8e61f0848e7"
        ], 
        "continent": "south america", 
        "datecollected": "1925-11-25T00:00:00+00:00", 
        "etag": "5e3ebe884e05e36633bae64e4cbf8d9bd9574a1e", 
        "typestatus": "voucher of <a href=\"http://arctos.database.museum/name/puma concolor\">puma concolor</a>, page 15 in <a href=\"http://arctos.database.museum/publication/10006576\">miller, fw. 1930</a>", 
        "recordnumber": "69", 
        "hasImage": true, 
        "kingdom": "animalia", 
        "highertaxon": "animalia; chordata; mammalia; carnivora; felidae;  (linnaeus, 1758)", 
        "class": "mammalia", 
        "scientificname": "puma concolor", 
        "locality": "descalvados", 
        "datemodified": "2015-01-06T18:30:10.855000+00:00", 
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
          "dwc_order_replaced", 
          "dwc_kingdom_replaced", 
          "dwc_continent_replaced", 
          "idigbio_isocountrycode_added", 
          "dwc_phylum_replaced", 
          "dwc_class_replaced"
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
  "lastModified": "2014-08-11T17:12:59.838Z", 
  "itemCount": 1, 
  "attribution": "Removed for Brevity", 
  "items": [
    {
      "etag": "fbf8aa861974205fa456148b3a50e2e1b6de8c9f", 
      "data": {
        "dcterms:type": "image", 
        "dcterms:format": "image/jpeg", 
        "dcterms:references": "http://arctos.database.museum/media/10323136", 
        "coreid": "urn:occurrence:Arctos:DMNS:Mamm:2390:1567886", 
        "dcterms:identifier": "http://arctos.database.museum/exit.cfm?target=http://arctos.database.museum/mediaUploads/demboski/dmns2390.jpeg", 
        "dcterms:created": "1930"
      }, 
      "uuid": "fd8b6d08-8ed7-4423-bb8d-f8e61f0848e7", 
      "indexTerms": {
        "hasSpecimen": true, 
        "uuid": "fd8b6d08-8ed7-4423-bb8d-f8e61f0848e7", 
        "dqs": 0, 
        "recordset": "0e2f3962-e905-48f2-a1c6-19d16e2bd5ba", 
        "records": [
          "3ba3aeba-3f20-4172-9a04-88cd4429766e"
        ], 
        "etag": "fbf8aa861974205fa456148b3a50e2e1b6de8c9f", 
        "datemodified": "2014-08-11T17:12:59.838000+00:00"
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
  "lastModified": "2015-04-14T19:22:03.157Z", 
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
  "itemCount": 6167, 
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
  "lastModified": "2015-04-14T19:22:03.157Z", 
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
  "itemCount": 6167, 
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
  "itemCount": 27521284, 
  "scientificname": {
    "undetermined": {
      "itemCount": 30855
    }, 
    "aphodius": {
      "itemCount": 34683
    }, 
    "unidentified": {
      "itemCount": 45565
    }, 
    "hymenoptera": {
      "itemCount": 46542
    }, 
    "aleocharinae": {
      "itemCount": 52369
    }, 
    "plethodon cinereus": {
      "itemCount": 35280
    }, 
    "curculionidae": {
      "itemCount": 35712
    }, 
    "peromyscus maniculatus": {
      "itemCount": 48814
    }, 
    "uta stansburiana": {
      "itemCount": 31260
    }, 
    "diptera": {
      "itemCount": 34663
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
  "itemCount": 1737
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
        }, 
        "uwbm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 83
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
        }, 
        "uwbm": {
          "itemCount": 2
        }
      }, 
      "itemCount": 31
    }, 
    "2010-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 10
        }, 
        "msb": {
          "itemCount": 1
        }, 
        "uwbm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 12
    }, 
    "2009-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 15
        }, 
        "msb": {
          "itemCount": 2
        }, 
        "uwbm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 18
    }, 
    "2005-01-01": {
      "institutioncode": {
        "crcm": {
          "itemCount": 1
        }, 
        "flmnh": {
          "itemCount": 11
        }, 
        "msb": {
          "itemCount": 14
        }, 
        "uwbm": {
          "itemCount": 2
        }
      }, 
      "itemCount": 28
    }, 
    "2007-01-01": {
      "institutioncode": {
        "flmnh": {
          "itemCount": 20
        }, 
        "msb": {
          "itemCount": 5
        }, 
        "uwbm": {
          "itemCount": 1
        }
      }, 
      "itemCount": 26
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
        "sbmnh": {
          "itemCount": 1
        }, 
        "uwbm": {
          "itemCount": 2
        }, 
        "cas": {
          "itemCount": 1
        }, 
        "flmnh": {
          "itemCount": 17
        }, 
        "nysm": {
          "itemCount": 1
        }, 
        "msb": {
          "itemCount": 3
        }
      }, 
      "itemCount": 25
    }, 
    "2011-01-01": {
      "institutioncode": {
        "utep": {
          "itemCount": 2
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
      "itemCount": 120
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
  "itemCount": 1737, 
  "rangeCount": 361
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
    "inhs:dead": {
      "fieldName": "data.inhs:dead", 
      "type": "string"
    }, 
    "inhs:total_Males": {
      "fieldName": "data.inhs:total_Males", 
      "type": "string"
    }, 
    "dwc:county": {
      "fieldName": "data.dwc:county", 
      "type": "string"
    }, 
    "dwc:locality": {
      "fieldName": "data.dwc:locality", 
      "type": "string"
    }, 
    "idigbio:tribe": {
      "fieldName": "data.idigbio:tribe", 
      "type": "string"
    }, 
    "dwc:infraspecificEpithet": {
      "fieldName": "data.dwc:infraspecificEpithet", 
      "type": "string"
    }, 
    "dwc:earliestEonOrLowestEonothem": {
      "fieldName": "data.dwc:earliestEonOrLowestEonothem", 
      "type": "string"
    }, 
    "dwc:rightsHolder": {
      "fieldName": "data.dwc:rightsHolder", 
      "type": "string"
    }, 
    "dwc:lifeStage": {
      "fieldName": "data.dwc:lifeStage", 
      "type": "string"
    }, 
    "dwc:taxonomicStatus": {
      "fieldName": "data.dwc:taxonomicStatus", 
      "type": "string"
    }, 
    "inhs:juv_females": {
      "fieldName": "data.inhs:juv_females", 
      "type": "string"
    }, 
    "inhs:location_Basin": {
      "fieldName": "data.inhs:location_Basin", 
      "type": "string"
    }, 
    "dwc:earliestAgeOrLowestStage": {
      "fieldName": "data.dwc:earliestAgeOrLowestStage", 
      "type": "string"
    }, 
    "inhs:superfamily": {
      "fieldName": "data.inhs:superfamily", 
      "type": "string"
    }, 
    "dwc:ownerInstitutionCode": {
      "fieldName": "data.dwc:ownerInstitutionCode", 
      "type": "string"
    }, 
    "dwc:taxonRank": {
      "fieldName": "data.dwc:taxonRank", 
      "type": "string"
    }, 
    "dwc:bed": {
      "fieldName": "data.dwc:bed", 
      "type": "string"
    }, 
    "dwc:country": {
      "fieldName": "data.dwc:country", 
      "type": "string"
    }, 
    "dwc:verbatimDepth": {
      "fieldName": "data.dwc:verbatimDepth", 
      "type": "string"
    }, 
    "inhs:instars_Female": {
      "fieldName": "data.inhs:instars_Female", 
      "type": "string"
    }, 
    "dwc:identificationID": {
      "fieldName": "data.dwc:identificationID", 
      "type": "string"
    }, 
    "dcterms:source": {
      "fieldName": "data.dcterms:source", 
      "type": "string"
    }, 
    "dwc:maximumElevationInMeters": {
      "fieldName": "data.dwc:maximumElevationInMeters", 
      "type": "string"
    }, 
    "inhs:instars_Male": {
      "fieldName": "data.inhs:instars_Male", 
      "type": "string"
    }, 
    "dwc:waterBody": {
      "fieldName": "data.dwc:waterBody", 
      "type": "string"
    }, 
    "dwc:family": {
      "fieldName": "data.dwc:family", 
      "type": "string"
    }, 
    "idigbio:associateCondition": {
      "fieldName": "data.idigbio:associateCondition", 
      "type": "string"
    }, 
    "idigbio:associateAuthor": {
      "fieldName": "data.idigbio:associateAuthor", 
      "type": "string"
    }, 
    "dwc:identificationReferences": {
      "fieldName": "data.dwc:identificationReferences", 
      "type": "string"
    }, 
    "symbiota:verbatimScientificName": {
      "fieldName": "data.symbiota:verbatimScientificName", 
      "type": "string"
    }, 
    "dwc:rights": {
      "fieldName": "data.dwc:rights", 
      "type": "string"
    }, 
    "dwc:island": {
      "fieldName": "data.dwc:island", 
      "type": "string"
    }, 
    "dwc:geodeticDatum": {
      "fieldName": "data.dwc:geodeticDatum", 
      "type": "string"
    }, 
    "dcterms:bibliographicCitation": {
      "fieldName": "data.dcterms:bibliographicCitation", 
      "type": "string"
    }, 
    "dwc:nomenclaturalCode": {
      "fieldName": "data.dwc:nomenclaturalCode", 
      "type": "string"
    }, 
    "dcterms:type": {
      "fieldName": "data.dcterms:type", 
      "type": "string"
    }, 
    "inhs:vouchered": {
      "fieldName": "data.inhs:vouchered", 
      "type": "string"
    }, 
    "idigbio:associateCommonName": {
      "fieldName": "data.idigbio:associateCommonName", 
      "type": "string"
    }, 
    "dwc:earliestEpochOrLowestSeries": {
      "fieldName": "data.dwc:earliestEpochOrLowestSeries", 
      "type": "string"
    }, 
    "fcc:datePicked": {
      "fieldName": "data.fcc:datePicked", 
      "type": "string"
    }, 
    "dwc:namePublishedIn": {
      "fieldName": "data.dwc:namePublishedIn", 
      "type": "string"
    }, 
    "dwc:verbatimCoordinateSystem": {
      "fieldName": "data.dwc:verbatimCoordinateSystem", 
      "type": "string"
    }, 
    "dwc:coordinateUncertaintyInMeters": {
      "fieldName": "data.dwc:coordinateUncertaintyInMeters", 
      "type": "string"
    }, 
    "dwc:day": {
      "fieldName": "data.dwc:day", 
      "type": "string"
    }, 
    "dwc:lithostratigraphicTerms": {
      "fieldName": "data.dwc:lithostratigraphicTerms", 
      "type": "string"
    }, 
    "dwc:identificationRemarks": {
      "fieldName": "data.dwc:identificationRemarks", 
      "type": "string"
    }, 
    "dwc:verbatimTaxonRank": {
      "fieldName": "data.dwc:verbatimTaxonRank", 
      "type": "string"
    }, 
    "dwc:individualID": {
      "fieldName": "data.dwc:individualID", 
      "type": "string"
    }, 
    "dwc:latestPeriodOrHighestSystem": {
      "fieldName": "data.dwc:latestPeriodOrHighestSystem", 
      "type": "string"
    }, 
    "idigbio:determinationHistory": {
      "fieldName": "data.idigbio:determinationHistory", 
      "type": "string"
    }, 
    "dwc:recordedBy": {
      "fieldName": "data.dwc:recordedBy", 
      "type": "string"
    }, 
    "dwc:order": {
      "fieldName": "data.dwc:order", 
      "type": "string"
    }, 
    "dcterms:references": {
      "fieldName": "data.dcterms:references", 
      "type": "string"
    }, 
    "dwc:islandGroup": {
      "fieldName": "data.dwc:islandGroup", 
      "type": "string"
    }, 
    "dcterms:accessRights": {
      "fieldName": "data.dcterms:accessRights", 
      "type": "string"
    }, 
    "dwc:group": {
      "fieldName": "data.dwc:group", 
      "type": "string"
    }, 
    "dwc:dateIdentified": {
      "fieldName": "data.dwc:dateIdentified", 
      "type": "string"
    }, 
    "idigbio:associatedFamily": {
      "fieldName": "data.idigbio:associatedFamily", 
      "type": "string"
    }, 
    "dwc:informationWithheld": {
      "fieldName": "data.dwc:informationWithheld", 
      "type": "string"
    }, 
    "dwc:scientificNameID": {
      "fieldName": "data.dwc:scientificNameID", 
      "type": "string"
    }, 
    "dwc:verbatimElevation": {
      "fieldName": "data.dwc:verbatimElevation", 
      "type": "string"
    }, 
    "dcterms:rightsHolder": {
      "fieldName": "data.dcterms:rightsHolder", 
      "type": "string"
    }, 
    "dwc:establishmentMeans": {
      "fieldName": "data.dwc:establishmentMeans", 
      "type": "string"
    }, 
    "dwc:taxonID": {
      "fieldName": "data.dwc:taxonID", 
      "type": "string"
    }, 
    "dwc:maximumDepthInMeters": {
      "fieldName": "data.dwc:maximumDepthInMeters", 
      "type": "string"
    }, 
    "inhs:live": {
      "fieldName": "data.inhs:live", 
      "type": "string"
    }, 
    "dwc:typeStatus": {
      "fieldName": "data.dwc:typeStatus", 
      "type": "string"
    }, 
    "dwc:verbatimLatitude": {
      "fieldName": "data.dwc:verbatimLatitude", 
      "type": "string"
    }, 
    "dwc:occurrenceStatus": {
      "fieldName": "data.dwc:occurrenceStatus", 
      "type": "string"
    }, 
    "fcc:subfamily": {
      "fieldName": "data.fcc:subfamily", 
      "type": "string"
    }, 
    "dwc:locationID": {
      "fieldName": "data.dwc:locationID", 
      "type": "string"
    }, 
    "dwc:basisOfRecord": {
      "fieldName": "data.dwc:basisOfRecord", 
      "type": "string"
    }, 
    "dwc:taxonRemarks": {
      "fieldName": "data.dwc:taxonRemarks", 
      "type": "string"
    }, 
    "dc:rights": {
      "fieldName": "data.dc:rights", 
      "type": "string"
    }, 
    "dwc:latestEpochOrHighestSeries": {
      "fieldName": "data.dwc:latestEpochOrHighestSeries", 
      "type": "string"
    }, 
    "dwc:dynamicProperties": {
      "fieldName": "data.dwc:dynamicProperties", 
      "type": "string"
    }, 
    "inhs:relic": {
      "fieldName": "data.inhs:relic", 
      "type": "string"
    }, 
    "dwc:municipality": {
      "fieldName": "data.dwc:municipality", 
      "type": "string"
    }, 
    "dwc:previousIdentifications": {
      "fieldName": "data.dwc:previousIdentifications", 
      "type": "string"
    }, 
    "dwc:latestAgeOrHighestStage": {
      "fieldName": "data.dwc:latestAgeOrHighestStage", 
      "type": "string"
    }, 
    "dwc:lowestBiostratigraphicZone": {
      "fieldName": "data.dwc:lowestBiostratigraphicZone", 
      "type": "string"
    }, 
    "dwc:vernacularName": {
      "fieldName": "data.dwc:vernacularName", 
      "type": "string"
    }, 
    "dwc:fieldNotes": {
      "fieldName": "data.dwc:fieldNotes", 
      "type": "string"
    }, 
    "dwc:institutionCode": {
      "fieldName": "data.dwc:institutionCode", 
      "type": "string"
    }, 
    "dwc:samplingEffort": {
      "fieldName": "data.dwc:samplingEffort", 
      "type": "string"
    }, 
    "dwc:class": {
      "fieldName": "data.dwc:class", 
      "type": "string"
    }, 
    "http://rs.tdwg.org/dwc/terms/MeasurementOrFact": {
      "coreid": {
        "fieldName": "data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.coreid", 
        "type": "string"
      }, 
      "dwc:measurementRemarks": {
        "fieldName": "data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementRemarks", 
        "type": "string"
      }, 
      "dwc:measurementValue": {
        "fieldName": "data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementValue", 
        "type": "string"
      }, 
      "dwc:measurementType": {
        "fieldName": "data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementType", 
        "type": "string"
      }, 
      "dwc:measurementUnit": {
        "fieldName": "data.http://rs.tdwg.org/dwc/terms/MeasurementOrFact.dwc:measurementUnit", 
        "type": "string"
      }
    }, 
    "inhs:formII_males": {
      "fieldName": "data.inhs:formII_males", 
      "type": "string"
    }, 
    "dwc:member": {
      "fieldName": "data.dwc:member", 
      "type": "string"
    }, 
    "dwc:verbatimLongitude": {
      "fieldName": "data.dwc:verbatimLongitude", 
      "type": "string"
    }, 
    "dwc:minimumDepthInMeters": {
      "fieldName": "data.dwc:minimumDepthInMeters", 
      "type": "string"
    }, 
    "dwc:verbatimLocality": {
      "fieldName": "data.dwc:verbatimLocality", 
      "type": "string"
    }, 
    "inhs:juv_males": {
      "fieldName": "data.inhs:juv_males", 
      "type": "string"
    }, 
    "idigbio:associateNotes": {
      "fieldName": "data.idigbio:associateNotes", 
      "type": "string"
    }, 
    "dwc:phylum": {
      "fieldName": "data.dwc:phylum", 
      "type": "string"
    }, 
    "dcterms:rights": {
      "fieldName": "data.dcterms:rights", 
      "type": "string"
    }, 
    "symbiotaverbatimScientificName": {
      "fieldName": "data.symbiotaverbatimScientificName", 
      "type": "string"
    }, 
    "dwc:relatedResourceID": {
      "fieldName": "data.dwc:relatedResourceID", 
      "type": "string"
    }, 
    "dwc:minimumElevationInMeters": {
      "fieldName": "data.dwc:minimumElevationInMeters", 
      "type": "string"
    }, 
    "dwc:associatedTaxa": {
      "fieldName": "data.dwc:associatedTaxa", 
      "type": "string"
    }, 
    "inhs:locationTrs": {
      "fieldName": "data.inhs:locationTrs", 
      "type": "string"
    }, 
    "dwc:samplingProtocol": {
      "fieldName": "data.dwc:samplingProtocol", 
      "type": "string"
    }, 
    "dwc:originalNameUsage": {
      "fieldName": "data.dwc:originalNameUsage", 
      "type": "string"
    }, 
    "dwc:startDayOfYear": {
      "fieldName": "data.dwc:startDayOfYear", 
      "type": "string"
    }, 
    "dwc:verbatimCoordinates": {
      "fieldName": "data.dwc:verbatimCoordinates", 
      "type": "string"
    }, 
    "idigbio:substrate": {
      "fieldName": "data.idigbio:substrate", 
      "type": "string"
    }, 
    "dwc:georeferencedDate": {
      "fieldName": "data.dwc:georeferencedDate", 
      "type": "string"
    }, 
    "inhs:formII_females": {
      "fieldName": "data.inhs:formII_females", 
      "type": "string"
    }, 
    "dwc:habitat": {
      "fieldName": "data.dwc:habitat", 
      "type": "string"
    }, 
    "dwc:scientificNameAuthorship": {
      "fieldName": "data.dwc:scientificNameAuthorship", 
      "type": "string"
    }, 
    "dwc:occurrenceID": {
      "fieldName": "data.dwc:occurrenceID", 
      "type": "string"
    }, 
    "dwc:associatedMedia": {
      "fieldName": "data.dwc:associatedMedia", 
      "type": "string"
    }, 
    "dwc:dataGeneralizations": {
      "fieldName": "data.dwc:dataGeneralizations", 
      "type": "string"
    }, 
    "inhs:location_RiverMile": {
      "fieldName": "data.inhs:location_RiverMile", 
      "type": "string"
    }, 
    "dwc:namePublishedInID": {
      "fieldName": "data.dwc:namePublishedInID", 
      "type": "string"
    }, 
    "inhs:location_Stream": {
      "fieldName": "data.inhs:location_Stream", 
      "type": "string"
    }, 
    "idigbio:associateDeterminedBy": {
      "fieldName": "data.idigbio:associateDeterminedBy", 
      "type": "string"
    }, 
    "dwc:earliestPeriodOrLowestSystem": {
      "fieldName": "data.dwc:earliestPeriodOrLowestSystem", 
      "type": "string"
    }, 
    "dwc:subgenus": {
      "fieldName": "data.dwc:subgenus", 
      "type": "string"
    }, 
    "dwc:decimalLatitude": {
      "fieldName": "data.dwc:decimalLatitude", 
      "type": "string"
    }, 
    "idigbio:hostFamily": {
      "fieldName": "data.idigbio:hostFamily", 
      "type": "string"
    }, 
    "dwc:georeferenceRemarks": {
      "fieldName": "data.dwc:georeferenceRemarks", 
      "type": "string"
    }, 
    "dwc:occurrenceRemarks": {
      "fieldName": "data.dwc:occurrenceRemarks", 
      "type": "string"
    }, 
    "row number": {
      "fieldName": "data.row number", 
      "type": "string"
    }, 
    "dwc:preparations": {
      "fieldName": "data.dwc:preparations", 
      "type": "string"
    }, 
    "dwc:identificationVerificationStatus": {
      "fieldName": "data.dwc:identificationVerificationStatus", 
      "type": "string"
    }, 
    "idigbio:subfamily": {
      "fieldName": "data.idigbio:subfamily", 
      "type": "string"
    }, 
    "idigbio:preparationCount": {
      "fieldName": "data.idigbio:preparationCount", 
      "type": "string"
    }, 
    "fcc:pickedBy": {
      "fieldName": "data.fcc:pickedBy", 
      "type": "string"
    }, 
    "dwc:eventRemarks": {
      "fieldName": "data.dwc:eventRemarks", 
      "type": "string"
    }, 
    "dwc:VerbatimEventDate": {
      "fieldName": "data.dwc:VerbatimEventDate", 
      "type": "string"
    }, 
    "dwc:associatedReferences": {
      "fieldName": "data.dwc:associatedReferences", 
      "type": "string"
    }, 
    "dwc:higherGeographyID": {
      "fieldName": "data.dwc:higherGeographyID", 
      "type": "string"
    }, 
    "idigbio:endangeredStatus": {
      "fieldName": "data.idigbio:endangeredStatus", 
      "type": "string"
    }, 
    "dwc:locationAccordingTo": {
      "fieldName": "data.dwc:locationAccordingTo", 
      "type": "string"
    }, 
    "dwc:georeferenceSources": {
      "fieldName": "data.dwc:georeferenceSources", 
      "type": "string"
    }, 
    "dwc:associatedSequences": {
      "fieldName": "data.dwc:associatedSequences", 
      "type": "string"
    }, 
    "dwc:formation": {
      "fieldName": "data.dwc:formation", 
      "type": "string"
    }, 
    "dwc:higherClassification": {
      "fieldName": "data.dwc:higherClassification", 
      "type": "string"
    }, 
    "dwc:catalogNumber": {
      "fieldName": "data.dwc:catalogNumber", 
      "type": "string"
    }, 
    "dwc:verbatimSRS": {
      "fieldName": "data.dwc:verbatimSRS", 
      "type": "string"
    }, 
    "dwc:Identification": {
      "dwc:identificationRemarks": {
        "fieldName": "data.dwc:Identification.dwc:identificationRemarks", 
        "type": "string"
      }, 
      "dwc:identifiedBy": {
        "fieldName": "data.dwc:Identification.dwc:identifiedBy", 
        "type": "string"
      }, 
      "dwc:specificEpithet": {
        "fieldName": "data.dwc:Identification.dwc:specificEpithet", 
        "type": "string"
      }, 
      "dwc:identificationReferences": {
        "fieldName": "data.dwc:Identification.dwc:identificationReferences", 
        "type": "string"
      }, 
      "idigbio:recordId": {
        "fieldName": "data.dwc:Identification.idigbio:recordId", 
        "type": "string"
      }, 
      "coreid": {
        "fieldName": "data.dwc:Identification.coreid", 
        "type": "string"
      }, 
      "dwc:scientificNameAuthorship": {
        "fieldName": "data.dwc:Identification.dwc:scientificNameAuthorship", 
        "type": "string"
      }, 
      "dwc:occurrenceID": {
        "fieldName": "data.dwc:Identification.dwc:occurrenceID", 
        "type": "string"
      }, 
      "dwc:dateIdentified": {
        "fieldName": "data.dwc:Identification.dwc:dateIdentified", 
        "type": "string"
      }, 
      "dwc:genus": {
        "fieldName": "data.dwc:Identification.dwc:genus", 
        "type": "string"
      }, 
      "dwc:scientificName": {
        "fieldName": "data.dwc:Identification.dwc:scientificName", 
        "type": "string"
      }, 
      "dwc:identificationQualifier": {
        "fieldName": "data.dwc:Identification.dwc:identificationQualifier", 
        "type": "string"
      }
    }, 
    "dwc:higherGeography": {
      "fieldName": "data.dwc:higherGeography", 
      "type": "string"
    }, 
    "dwc:individualCount": {
      "fieldName": "data.dwc:individualCount", 
      "type": "string"
    }, 
    "dwc:decimalLongitude": {
      "fieldName": "data.dwc:decimalLongitude", 
      "type": "string"
    }, 
    "dwc:datasetName": {
      "fieldName": "data.dwc:datasetName", 
      "type": "string"
    }, 
    "dwc:month": {
      "fieldName": "data.dwc:month", 
      "type": "string"
    }, 
    "dwc:georeferencedBy": {
      "fieldName": "data.dwc:georeferencedBy", 
      "type": "string"
    }, 
    "dwc:eventTime": {
      "fieldName": "data.dwc:eventTime", 
      "type": "string"
    }, 
    "dwc:identificationQualifier": {
      "fieldName": "data.dwc:identificationQualifier", 
      "type": "string"
    }, 
    "idigbio:associateRelationship": {
      "fieldName": "data.idigbio:associateRelationship", 
      "type": "string"
    }, 
    "dwc:behavior": {
      "fieldName": "data.dwc:behavior", 
      "type": "string"
    }, 
    "dwc:specificEpithet": {
      "fieldName": "data.dwc:specificEpithet", 
      "type": "string"
    }, 
    "dwc:countryCode": {
      "fieldName": "data.dwc:countryCode", 
      "type": "string"
    }, 
    "idigbio:associateIdentifier": {
      "fieldName": "data.idigbio:associateIdentifier", 
      "type": "string"
    }, 
    "dwc:kingdom": {
      "fieldName": "data.dwc:kingdom", 
      "type": "string"
    }, 
    "dwc:fieldNumber": {
      "fieldName": "data.dwc:fieldNumber", 
      "type": "string"
    }, 
    "dwc:coordinatePrecision": {
      "fieldName": "data.dwc:coordinatePrecision", 
      "type": "string"
    }, 
    "inhs:juv_undetermined": {
      "fieldName": "data.inhs:juv_undetermined", 
      "type": "string"
    }, 
    "dcterms:language": {
      "fieldName": "data.dcterms:language", 
      "type": "string"
    }, 
    "id": {
      "fieldName": "data.id", 
      "type": "string"
    }, 
    "dwc:stateProvince": {
      "fieldName": "data.dwc:stateProvince", 
      "type": "string"
    }, 
    "dwc:eventDate": {
      "fieldName": "data.dwc:eventDate", 
      "type": "string"
    }, 
    "inhs:total_females": {
      "fieldName": "data.inhs:total_females", 
      "type": "string"
    }, 
    "dwc:collectionID": {
      "fieldName": "data.dwc:collectionID", 
      "type": "string"
    }, 
    "idigbio:recordId": {
      "fieldName": "data.idigbio:recordId", 
      "type": "string"
    }, 
    "dwc:collectionCode": {
      "fieldName": "data.dwc:collectionCode", 
      "type": "string"
    }, 
    "dwc:nameAccordingTo": {
      "fieldName": "data.dwc:nameAccordingTo", 
      "type": "string"
    }, 
    "idigbio:barcodeValue": {
      "fieldName": "data.idigbio:barcodeValue", 
      "type": "string"
    }, 
    "dwc:georeferenceVerificationStatus": {
      "fieldName": "data.dwc:georeferenceVerificationStatus", 
      "type": "string"
    }, 
    "dwc:associatedOccurrences": {
      "fieldName": "data.dwc:associatedOccurrences", 
      "type": "string"
    }, 
    "inhs:formI_males": {
      "fieldName": "data.inhs:formI_males", 
      "type": "string"
    }, 
    "dwc:genus": {
      "fieldName": "data.dwc:genus", 
      "type": "string"
    }, 
    "dwc:continent": {
      "fieldName": "data.dwc:continent", 
      "type": "string"
    }, 
    "dwc:sex": {
      "fieldName": "data.dwc:sex", 
      "type": "string"
    }, 
    "dwc:identifiedBy": {
      "fieldName": "data.dwc:identifiedBy", 
      "type": "string"
    }, 
    "http://symbiota.org/terms/verbatimScientificName": {
      "fieldName": "data.http://symbiota.org/terms/verbatimScientificName", 
      "type": "string"
    }, 
    "dwc:disposition": {
      "fieldName": "data.dwc:disposition", 
      "type": "string"
    }, 
    "dwc:preparation": {
      "fieldName": "data.dwc:preparation", 
      "type": "string"
    }, 
    "dwc:latestEraOrHighestErathem": {
      "fieldName": "data.dwc:latestEraOrHighestErathem", 
      "type": "string"
    }, 
    "idigbio:associatedRelationship": {
      "fieldName": "data.idigbio:associatedRelationship", 
      "type": "string"
    }, 
    "dwc:accessRights": {
      "fieldName": "data.dwc:accessRights", 
      "type": "string"
    }, 
    "dwc:institutionID": {
      "fieldName": "data.dwc:institutionID", 
      "type": "string"
    }, 
    "dwc:locationRemarks": {
      "fieldName": "data.dwc:locationRemarks", 
      "type": "string"
    }, 
    "dwc:reproductiveCondition": {
      "fieldName": "data.dwc:reproductiveCondition", 
      "type": "string"
    }, 
    "dwc:ResourceRelationship": {
      "coreid": {
        "fieldName": "data.dwc:ResourceRelationship.coreid", 
        "type": "string"
      }, 
      "dwc:relationshipOfResource": {
        "fieldName": "data.dwc:ResourceRelationship.dwc:relationshipOfResource", 
        "type": "string"
      }, 
      "dwc:scientificName": {
        "fieldName": "data.dwc:ResourceRelationship.dwc:scientificName", 
        "type": "string"
      }, 
      "dwc:relatedResourceID": {
        "fieldName": "data.dwc:ResourceRelationship.dwc:relatedResourceID", 
        "type": "string"
      }
    }, 
    "dwc:eventID": {
      "fieldName": "data.dwc:eventID", 
      "type": "string"
    }, 
    "idigbio:subgenus": {
      "fieldName": "data.idigbio:subgenus", 
      "type": "string"
    }, 
    "dwc:endDayOfYear": {
      "fieldName": "data.dwc:endDayOfYear", 
      "type": "string"
    }, 
    "dwc:scientificName": {
      "fieldName": "data.dwc:scientificName", 
      "type": "string"
    }, 
    "dwc:nomenclaturalStatus": {
      "fieldName": "data.dwc:nomenclaturalStatus", 
      "type": "string"
    }, 
    "dwc:otherCatalogNumbers": {
      "fieldName": "data.dwc:otherCatalogNumbers", 
      "type": "string"
    }, 
    "dwc:verbatimEventDate": {
      "fieldName": "data.dwc:verbatimEventDate", 
      "type": "string"
    }, 
    "dwc:recordNumber": {
      "fieldName": "data.dwc:recordNumber", 
      "type": "string"
    }, 
    "dwc:earliestEraOrLowestErathem": {
      "fieldName": "data.dwc:earliestEraOrLowestErathem", 
      "type": "string"
    }, 
    "idigbio:preservative": {
      "fieldName": "data.idigbio:preservative", 
      "type": "string"
    }, 
    "dwc:georeferenceProtocol": {
      "fieldName": "data.dwc:georeferenceProtocol", 
      "type": "string"
    }, 
    "dcterms:modified": {
      "fieldName": "data.dcterms:modified", 
      "type": "string"
    }, 
    "fcc:superfamily": {
      "fieldName": "data.fcc:superfamily", 
      "type": "string"
    }, 
    "dwc:footprintWKT": {
      "fieldName": "data.dwc:footprintWKT", 
      "type": "string"
    }, 
    "dwc:datasetID": {
      "fieldName": "data.dwc:datasetID", 
      "type": "string"
    }, 
    "dwc:year": {
      "fieldName": "data.dwc:year", 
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


---------


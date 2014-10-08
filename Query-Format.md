```json
{
  "family": "asteraceae"
}
```

```json
{
  "hasImage": true
}
```

```json
{
  "data": {
    "type": "fulltext",
    "value": "aster"
  }
}
```

```json
{
  "scientificname": {
    "type": "exists"
  }
}
```

```json
{
  "minelevation": {
    "type": "range",
    "gte": "100",
    "lte": "200"
  }
}
```

```json
{
  "geopoint": {
    "type": "geo_bounding_box",
    "top_left": {
      "lat": 19.23,
      "lon": -130
    },
    "bottom_right": {
      "lat": -45.1119,
      "lon": 179.99999
    }
  }
}
```
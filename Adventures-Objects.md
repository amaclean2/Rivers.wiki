## Object Breakdowns

### GeoJSON Object
```javascript
{
  type: 'FeatureCollection,
  features: GeoJSONFeature[]
}
```

|Key|Type|Description|
|--|--|--|
|`type`|"FeatureCollection"| |
|`features`|[GeoJSON-Feature](#geojson-feature)[]| | 

### GeoJSON Feature
```javascript
{
  type: 'Feature,
  geometry: {
    type: 'Point' | 'LineString'
    coordinates: [lng, lat] | [lng, lat][]
  },
  id: Int
  properties: {
    adventureType: adventureType
    adventureName: String
    color: String
  }
}
```

|Key|Type|Description|
|--|--|--|
|`type`|"Feature"| |
|`geometry`|Object| |
|`geometry.type`|`Point | Linestring`| |
|`geometry.coordinates`|[Float, Float]|An array of two floats representing, longitude and latitude|
|`id`|Int|The feature id|
|`properties`|Object| |
|`properties.adventureType`|[AdventureType](#adventuretype)| |
|`properties.adventureName`|String|The name of the adventure|
|`properties.color`|String|The line color portrayed on the map|

### AdventureType
```javascript
enum('ski' | 'climb' | 'hike' | 'bike' | 'skiApproach')
```

### Coordinates Object
```javascript
{
  lat: Float,
  lng: Float
}
```

### GeoJSON Coordinates Object
```javascript
[lng, lat]
```
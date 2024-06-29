# Short Adventure
```javascript
{
  adventure_id: Int
  adventure_name: String
  adventure_type: AdventureType
  difficulty: String
  rating: String
  nearest_city: String
  coordinates: Coordinates
  path: GeoJSONCoordinates[]?
}
```

|Key|Type|Description|
|--|--|--|
|`adventure_id`|Int| |
|`adventure_name`|String| |
|`adventure_type`|[AdventureType](#adventuretype)| | 
|`difficulty`|String|The adventure difficulty score followed by ':' followed by the number of votes to calculate the average|
|`rating`|String|The adventure rating score followed by ':' followed by the number of votes to calculate the average|
|`nearest_city`|String|City, State|
|`coordinates`|[Coordinates](#coordinates-object)| |
|`path`|[GeoJSON Coordinates](#geojson-coordinates-object)[]|If the current adventure has a map path associated with it, this will be an array of coordinates otherwise an empty array. ***Note:** This property doesn't exist on all `shortAdventure` types*|

# Generic Adventure Object
```javascript
{
  id: Int
  adventure_name: String
  adventure_type: AdventureType
  bio: String
  creator: ShortUser
  date_created: Int
  difficulty: String
  rating: String
  nearest_city: String
  coordinates: Coordinates
  path: GeoJSONCoordinates[]?
  points: GeoJSONCoordinates[]?
  elevations: [Double, Double][]?
  season: String
  images: String[]
  breadcrumb: BreadcrumbObject[]
  todo_users: ShortUser[]
  completed_users: ShortUser[]
  public: Boolean
}
```

|Key|Type|Description|
|--|--|--|
|`id`|Int| |
|`adventure_name`|String| |
|`adventure_type`|[AdventureType](#adventuretype)| | 
|`bio`|String| | 
|`creator`|[ShortUser](https://github.com/amaclean2/Rivers/wiki/User-Objects#short-user)|Details about the creator of the adventure|
|`date_created`|Int|A timestamp of when the object was created|
|`difficulty`|String|The adventure difficulty score followed by ':' followed by the number of votes to calculate the average|
|`rating`|String|The adventure rating score followed by ':' followed by the number of votes to calculate the average|
|`nearest_city`|String|City, State|
|`coordinates`|[Coordinates](#coordinates-object)| |
|`path`|[GeoJSON Coordinates](#geojson-coordinates-object)[]|If the current adventure has a map path associated with it, this will be an array of coordinates otherwise an empty array.  **Note:** *This property doesn't exist on all adventure types. It is only on adventures with a path on the map*|
|`points`|[GeoJSON Coordinates](#geojson-coordinates-object)[]|This denotes the series of points to edit the path. It doesn't always equate to the length of path in instances where path is matched to a road or trail.  **Note:** *This property doesn't exist on all adventure types. It is only on adventures with a path on the map*|
|`elevations`|[Double, Double][]|The first number in the pair is the elevation of the point, the second number is the distance from the start of the path so the points can be graphed. `elevations` will only be populated if `path` is, otherwise it will be an empty set. **Note:** *This property doesn't exist on all adventure types. It is only on adventures with a path on the map*|
|`public`|Boolean| |
|`season`|String|A stringified array of booleans for each month|
|`images`|String[]|A list of url strings for the image CDN|
|`breadcrumb`|[Breadcrumb Object](https://github.com/amaclean2/Rivers/wiki/Zones-Objects#breadcrumb-object)[]| |
|`todo_users`|[ShortUser](https://github.com/amaclean2/Rivers/wiki/User-Objects#short-user)[]|The users that want to complete this adventure|
|`completed_users`|[ShortUser](https://github.com/amaclean2/Rivers/wiki/User-Objects#short-user)[]|The users that have completed this adventure|

## Ski Adventure Object
```javascript
{
  ...GenericAdventureObject
  avg_angle: Int
  max_angle: Int
  aspect: String
  summit_elevation: Int
  base_elevation: Int
  exposure: Int
}
```

|Key|Type|Description|
|--|--|--|
|`genericAdventureObject`|[GenericAdventureObject](#generic-adventure-object)| |
|`avg_angle`|Int| |
|`max_angle`|Int| | 
|`aspect`|String|Cardinal compass directions "XX"|
|`summit_elevation`|Int|In feet|  
|`base_elevation`|Int|In feet| 
|`exposure`|Int|Scale of 0-5| 

## Climb Adventure Object
```javascript
{
  ...GenericAdventureObject
  first_ascent: String
  pitches: Int
  protection: String
  approach: String
  climb_type: ClimbType
}
```

|Key|Type|Description|
|--|--|--|
|`genericAdventureObject`|[GenericAdventureObject](#generic-adventure-object)| |
|`first_ascent`|String|Name or bio of the first ascent of the climb|
|`pitches`|Int|Number of pitches of the climb| 
|`protection`|String|A description of what protection is needed to complete the climb|
|`approach`|String|A description of the approach to the climb|  
|`climb_type`|[ClimbType](#climbtype)|Enum describing the type of the climb|

## Hike Adventure Object
```javascript
{
  ...GenericAdventureObject
  summit_elevation: Int
  base_elevation: Int
  climb: Int
  descent: Int
}
```

|Key|Type|Description|
|--|--|--|
|`genericAdventureObject`|[GenericAdventureObject](#generic-adventure-object)| |
|`summit_elevation`|Int|Highest elevation of the hike|
|`base_elevation`|Int|Lowest elevation of the hike| 
|`climb`|Int|The amount of elevation gain throughout the hike|
|`descent`|Int|The amount of elevation lost throughout the hike|  

## Bike Adventure Object
```javascript
{
  ...GenericAdventureObject
  summit_elevation: Int
  base_elevation: Int
  climb: Int
  descent: Int
}
```

|Key|Type|Description|
|--|--|--|
|`genericAdventureObject`|[GenericAdventureObject](#generic-adventure-object)| |
|`summit_elevation`|Int|Highest elevation of the hike|
|`base_elevation`|Int|Lowest elevation of the hike| 
|`climb`|Int|The amount of elevation gain throughout the hike|
|`descent`|Int|The amount of elevation lost throughout the hike| 

## Ski Approach Adventure Object
```javascript
{
  ...GenericAdventureObject
  summit_elevation: Int
  base_elevation: Int
  gear: String
  exposure: Int
}
```

|Key|Type|Description|
|--|--|--|
|`genericAdventureObject`|[GenericAdventureObject](#generic-adventure-object)| |
|`summit_elevation`|Int|Highest elevation of the hike|
|`base_elevation`|Int|Lowest elevation of the hike| 
|`gear`|String|A stringified JSON list of booleans coorelating to each item in the gear list. TODO: parse this list.|
|`exposure`|Int|A rating from 0-5 of the exposure of the approach| 

## GeoJSON Object
```javascript
{
  type: "FeatureCollection",
  features: GeoJSONFeature[]
}
```

|Key|Type|Description|
|--|--|--|
|`type`|"FeatureCollection"| |
|`features`|[GeoJSON Feature](#geojson-feature)[]| | 

## GeoJSON Feature
```javascript
{
  type: "Feature",
  geometry: {
    type: "Point" | "LineString"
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
|`geometry.type`|`"Point" or "Linestring"`| |
|`geometry.coordinates`|[Float, Float]|An array of two floats representing, longitude and latitude|
|`id`|Int|The feature id|
|`properties`|Object| |
|`properties.adventureType`|[AdventureType](#adventuretype)| |
|`properties.adventureName`|String|The name of the adventure|
|`properties.color`|String|The line color portrayed on the map|

## ClimbType
```javascript
enum('sport' | 'boulder' | 'trad' | 'alpine' | 'ice')
```

## AdventureType
```javascript
enum('ski' | 'climb' | 'hike' | 'bike' | 'skiApproach')
```

## Coordinates Object
```javascript
{
  lat: Float,
  lng: Float
}
```

## GeoJSON Coordinates Object
```javascript
[lng, lat]
```
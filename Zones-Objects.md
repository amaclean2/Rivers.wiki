# Zone Object
```javascript
{
  zone_name: String,
  id: Int,
  adventure_type: AdventureType,
  bio: String,
  approach: String,
  nearest_city: String,
  date_created: Int,
  creator_id: Int,
  creator_name: String,
  creator_email: String,
  creator_picture_url: String,
  coordinates: CoordinatesObject,
  public: Boolean,
  adventures: SubAdventure[],
  zones: SubZone[],
  breadcrumb: BreadcrumbObject[],
  images: String[]
}
```

|Key|Type|Description|
|--|--|--|
|`zone_name`|String| |
|`id`|Int| |
|`adventure_type`|[AdventureType](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#adventuretype)|Zone adventure type|
|`bio`|String| |
|`approach`|String|A description of the approach path to the given zone|
|`nearest_city`|String| |
|`date_created`|Int|A js timestamp denoting when the zone was created|    
|`creator_id`|Int|Maps to a user id that created the adventure|
|`creator_name`|String|Formatted as `first_name last_name` of the user that created this adventure|
|`creator_email`|String|The email from the user account that created the adventure|
|`creator_picture_url`|String|A url string of the user that created this adventure|
|`coordinates`|[CoordinatesObject](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#coordinates-object)| |  
|`public`|Boolean|A boolean describing if the zone is public or private|
|`adventures`|[AdventureObject](#sub-adventure-object)[]|Describing each sub adventure|
|`zones`|[ZoneObject](#sub-zone-object)[]|describing each sub zone|
|`breadcrumb`|[BreadcrumbObject](#breadcrumb-object)[]| |
|`images`|String[]|An array of image urls|

# Short Zone Object
```javascript
{
  zone_id: Int,
  zone_name: String,
  adventure_type: AdventureType,
  nearest_city: String,
  coordinates: CoordinatesObject
}
```

|Key|Type|Description|
|--|--|--|
|`zone_id`|Int| |
|`zone_name`|String| |
|`adventure_type`|[AdventureType](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#adventuretype)| |
|`nearest_city`|String|Formatted as `City, State`|
|`coordinates`|[CoordinatesObject](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#coordinates-object)| |

## Sub-adventure Object
```javascript
{
  adventure_type: AdventureType,
  adventure_name: String,
  adventure_id: Int,
  public: Boolean,
  path: GeoJSONCoordinateObject[],
  coordinates: CoordinatesObject
}
```

|Key|Type|Description|
|--|--|--|
|`adventure_type`|[AdventureType](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#adventuretype)|Zone adventure type|
|`adventure_id`|Int|Correlates to the id of the adventure| 
|`public`|Boolean|A boolean describing if the adventure is public or private|
|`path`|[GeoJSONCoordinate](https://github.com/amaclean2/Rivers/blob/main/APIDocs/Adventures.md#geojson-coordinates-object)[]| |
|`coordinates`|[Coordinates](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#coordinates-object)| |

## Sub-zone Object
```javascript
{
  adventure_type: AdventureType,
  zone_name: String,
  zone_id: Int,
  public: Boolean,
  coordinates: CoordinatesObject
}
```

|Key|Type|Description|
|--|--|--|
|`adventure_type`|[AdventureType](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#adventuretype)|Zone adventure type|
|`zone_id`|Int|Correlates to the id of the zone| 
|`public`|Boolean|A boolean describing if the zone is public or private|
|`coordinates`|[Coordinates](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#coordinates-object)| |

## Breadcrumb Object
```javascript
{
  adventure_type: AdventureType,
  name: String,
  id: Int,
  category_type: CategoryType
}
```

|Key|Type|Description|
|--|--|--|
|`adventure_type`|[AdventureType](https://github.com/amaclean2/Rivers/wiki/Adventures-Objects#adventuretype)|Zone adventure type|
|`id`|Int|Correlates to the id of the zone or adventure| 
|`name`|Boolean|The name of the zone or adventure|
|`category_type`|[CategoryType](#category-type)|Describes an adventure or zone|

## Category Type
```javascript
enum('adventure' | 'zone')
```

**Description:**  
Differentiating between an adventure and a zone
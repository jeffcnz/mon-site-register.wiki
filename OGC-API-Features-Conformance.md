
## Key
:x: Not Implemented or doesn't meet the standard 
:question: Partial Implementation  
:ballot_box_with_check:  Implemented, but no test script  
:heavy_check_mark:  Implemented and test script passes  

# Core
## API Landing Page (7.2)
### Requirements

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 1A | GET operation on path / | :ballot_box_with_check: | Json and html response. |
| Req. 2A | Success gives status code 200| :ballot_box_with_check: |  |
| Req. 2B | Content has links to API definition, conformance and collections | :ballot_box_with_check: |  |

## API Definition (7.3)

### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 3A | All URI's support GET method | :ballot_box_with_check: |  |
| Req. 4A | A GET request for an API document provides a document. | :ballot_box_with_check:  |  |


### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 1A | If Open API then should conform to requirements class.  | :question: | OpenAPI3 addin used, not tested. |

### Permissions
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Perm. 1 | The api definition can be a subresource. | :ballot_box_with_check: | Definition at path /API  |

## Conformance Class Declaration (7.4)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 5A | GET operation on /conformance supported | :ballot_box_with_check: |  |
| Req. 6A | Successful operation gives a response code 200 | :ballot_box_with_check: |  |
| Req. 6B | Content conforms to schema | :ballot_box_with_check: | Additional list included to help html rendering |

## HTTP 1.1 (7.5)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 7A | Server conforms to HTTP1.1 | :ballot_box_with_check: | Built using Django |
| Req. 7B | For https server conforms to HTTP over TLS | :ballot_box_with_check: | Server supports TLS 1.2 |

### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 2A | Server should support method HEAD for all that support GET | :ballot_box_with_check: | Default Django HEAD methods handled as GET |

### Permissions
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Perm. 2 | Servers may support other capabilities and status codes. |  |  |

## Unknown or invalid queries (7.6)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 8A | 400 response if invalid query parameter | :ballot_box_with_check: |  |
| Req. 9A | 400 response if invalid query parameter value | :ballot_box_with_check: |  |

## Web caching (7.7)
### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 3A | Entity tags and headers should be supported |  |  |


## Cross origin requests (7.8)
### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 4A | Cross origin requests should be supported |  |  |

## Encodings (7.9)
### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 5A | HTML encoding should be supported | :ballot_box_with_check: |  |
| Rec. 6A | GeoJSON encoding for features and feature collections should be supported | :ballot_box_with_check: |  |

## String Internationalisation (7.10)
### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 7A | The server should include information about the language of each string value | :question: | The language of the page is specified.  Translation is not enabled. |

## Coordinate Reference Systems (7.11)
### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 10A | All spatial geometries shall be in WGS 84 long/lat or WGS 84 long lat ellipsoidal height | :ballot_box_with_check:  | WGS 84 long/lat implemented |

## Link Headers (7.12)
### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 8A | Links included in the payload should also be included as link headers. |  |  |

## Feature Collections (7.13)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 11A | Get operation on  /collections supported | :ballot_box_with_check: |  |
| Req. 12A | Success of the get operation shall give a 200 status code | :ballot_box_with_check:  |  |
| Req. 12B | The response content shall conform with the schema | :ballot_box_with_check: |  |
| Req. 13A | The response shall have links to the document and the response in every other media type supported by the server. | :ballot_box_with_check: |  |
| Req. 13B | All links must have the rel and type link parameters | :ballot_box_with_check: |  |
| Req. 14A | Available feature collections must be provided in the property collections | :ballot_box_with_check: |  |
| Req. 15A | Each feature collection must include an item for each supported encoding with a link to the resource. | :ballot_box_with_check: |  |
| Req. 15B | All links must have rel and type properties | :ballot_box_with_check: |  |
| Req. 16A | Each collection shall provide the extent as a BBox and a temporal extent | :ballot_box_with_check: |  |
| Req. 16B | If a feature has multiple properties with spatial or temporal information the server can decide what property to use to determine the extent. | :ballot_box_with_check: | Only single spatial and temporal extents |

### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 9A | If other descriptive links exist the response should provide links to those resources. |  |  |
| Rec. 9B | The link type parameter should be provided for each link. |  |  |
| Rec. 9C | For resources describing a feature collection the links should be set in the links property of the object. |  |  |
| Rec. 9D | Description types. |  |  |
| Rec. 10A | The licence should be linked from each feature collection. | :ballot_box_with_check: |  |
| Rec. 10B | The licence may be in the top level links property of the response. | :ballot_box_with_check: |  |
| Rec. 10C | Links to different content types of the licence can be provided, html and text links should be provided. | :ballot_box_with_check: |  |
| Rec. 11A | Only a single BBox and time interval should be provided unless it is important | :ballot_box_with_check: |  |

### Permissions
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Perm. 3A | Servers may limit the number of items in collections |  |  |
| Perm. 4A | Only spatial and temporal extents required, but other extents may be added |  |  |
| Perm. 4B | Spatial extents are in WGS84 and temporal in Gregorian Calendar. | :ballot_box_with_check: |  |
| Perm. 4C | Extensions may add reference systems to the extent. |  |  |

## Feature Collection (7.14)
### Requirements

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 17A | Get operations shall be supported at the path /collections/{collectionid} | :ballot_box_with_check: | /collections/sites |
| Req. 17B | The parameter collections id is each feature in the collections response path | :ballot_box_with_check: |  |
| Req. 18A | A successful operation shall give a 200 code | :ballot_box_with_check: |  |
| Req. 18B | The content of the response shall be consistent with the response from the /collections response | :ballot_box_with_check: |  |

## Features (7.15)
### Requirements

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 19A | Get operation on the path /collections/{collectionid}/items is supported | :ballot_box_with_check: |  |
| Req. 19B | The parameter collections id is each feature in the collections response path | :ballot_box_with_check: |  |
| Req. 20A | Result limit query is supported | :ballot_box_with_check:  |  |
| Req. 21A | The response shall not contain more features that the limit requested | :ballot_box_with_check:  |  |
| Req. 21B | Only first level items are counted in the limit, not nested info. | :ballot_box_with_check:  |  |
| Req. 22A | Bounding box queries are supported | :ballot_box_with_check: | Out of the box django rest GIS (modified name)  |
| Req. 23A | Only results intersecting the bbox shall be returned | :ballot_box_with_check: | Out of the box django rest GIS (modified name) |
| Req. 23B | If features have multiple spatial geometries the server decides which to use | :ballot_box_with_check: | Single geometry |
| Req. 23C | Features with no geometry shall be returned from a bounding box query | :ballot_box_with_check: | Locations are required fields, but the bbox query has been modified to return sites with no location. |
| Req. 23D | The bbox is provided in 4 or 6 numbers | :ballot_box_with_check:  | 4 numbers |
| Req. 23E | The bbox shall use WGS84 | :ballot_box_with_check:  |  |
| Req. 23F | The coordinate values shall be in the extent of the CRS | :ballot_box_with_check: | Bounding box inputs validated |
| Req. 24A | Datetime  queries are supported | :ballot_box_with_check: |  |
| Req. 25A | Only features having a temporal geometry intersecting the datetime query shall be returned | :ballot_box_with_check: |  |
| Req. 25B | The server decides which temporal property is relevant | :ballot_box_with_check: | Agency from and to dates are currently used. |
| Req. 25C | The datetime filter must return all features with no temporal geometry | :ballot_box_with_check: |  |
| Req. 25D | Temporal geometries are either values or intervals | :ballot_box_with_check: |  |
| Req. 25E | date-time syntax specification is met | :ballot_box_with_check: | Format is not rigorously enforced, ISO format is accepted, but not necessarily required. |
| Req. 25F | Open time ranges are denoted by either space or .. | :ballot_box_with_check: |  |
| Req. 26A | Combinations of filters shall provide a valid (200) response | :ballot_box_with_check: |  |
| Req. 26B | Only selected features shall be returned | :ballot_box_with_check: |  |
| Req. 27A | Response documents shall have links to themselves and all different media versions. | :ballot_box_with_check: |  |
| Req. 28A | All links shall have rel and type keywords | :ballot_box_with_check: |  |
| Req. 29A | If a timeStamp included it must be the timestamp of the response. |  |  |
| Req. 30A | If property numberMatched is in the response it must match the number of features. | :ballot_box_with_check: |  |
| Req. 30B | The numberMatched may be omitted if difficult or unknown | N/A | numberMatched is provided |
| Req. 31A | If property numberReturned in the response value must match number of features returned. | :ballot_box_with_check: |  |
| Req. 31B | The numberReturned may be omitted if difficult or unknown | N/A | numberReturned is provided. |

### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 12A | Filters on simple parameters should be provided | :ballot_box_with_check: | Filter on site name contains is provided. Filter on agency is also provided.|
| Rec. 13A | Response should link to next page if more features available. | :ballot_box_with_check: |  |
| Rec. 14A  | Following the link gives more features. | :ballot_box_with_check: |  |
| Rec. 15A  | The number of features on each page should be consistent | :ballot_box_with_check: |  |

### Permissions
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Perm. 5A | The default limit values may be changed |  | Default limit values can be set in the settings file. |
| Perm. 6A | Less features may be returned. | :ballot_box_with_check: |  |
| Perm. 7A | A previous page link can be provided | :ballot_box_with_check: |  |

## Feature (7.16)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 32A | Every item in a feature collection must be available from /collections/{collectionId}/items/{featureId} | :ballot_box_with_check: |  |
| Req. 32B | collectionid is the collection, feature id is the local identifier. | :ballot_box_with_check: |  |
| Req. 33A | A successful request for a feature id shall have response code 200 | :ballot_box_with_check:  |  |
| Req. 34A | The 200 response shall contain links to itself, other media type representations and the parent collection. | :ballot_box_with_check:  |  |
| Req. 34B | All links shall have the rel and type link parameters | :ballot_box_with_check:  |  |

### Permissions
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Perm. 8A | As a minimum the feature id must be unique.  Stricter rules can apply. | :ballot_box_with_check:  | Feature ID is the primary key |

# Encodings
## HTML (8.2)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 35A | Every request supports html | :ballot_box_with_check:  |  |
| Req. 36A | Every 200 response shall be in html-5.  The body must include the schema info and links in <a> elements | :ballot_box_with_check: |  |

### Recommendations
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 16A | The html should be tagged with Schema.org annotations. | :ballot_box_with_check: | RDFa tags for Schema.org are included, can be improved. |

## GeoJSON (8.3)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 37A | 200 responses from the server shall support geo+json and json | :ballot_box_with_check: |  |
| Req. 38A | geo+json responses shall be valid FeatureCollections or Features | :ballot_box_with_check: |  |
| Req. 38B | Links specified in earlier section shall be added in an extension property with name links | :ballot_box_with_check: |  |
| Req. 38C | All json responses conform with Core schema requirements | :ballot_box_with_check: |  |

## GML Level 0 (8.4)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 39A | 200 responses  from the server shall support gml+xml and xml | :x: |  |
| Req. 40A | The root xml shall conform with the specification | :x: |  |
| Req. 40B | Feature representations shall conform to GML simple features profile level 0 | :x: |  |
| Req. 40C | Schema shall validate against OGC features core schema | :x: |  |
| Req. 41A | If a property timeSTamp included it shall be in the header as Date | :x: |  |
| Req. 41B | If property numberMatched in response it shall be in the header as OGC-NumberMatched | :x: |  |
| Req. 41C | If property numberReturned in response it shall be in the header as OGC-NumberReturned | :x: |  |
| Req. 41D | If links included each link shall be in the header as Link | :x: |  |

## GML Level 2 (8.5)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 42A | 200 responses  from the server shall support gml+xml and xml | :x: |  |
| Req. 43A | Content meets requirements | :x: |  |
| Req. 44A | Header content meets requirements | :x: |  |

# OpenAPI 3.0
## Basic (9.1)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 45A | OpenAPI definition in json and html available. |  |  |
| Req. 46A | Json representation conforms with OpenAPI Spec 3.0 |  |  |
| Req. 47A | All capabilities specified in the OpenAPI definition implemented |  |  |

## Complete Definition (9.2)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 48A | OpenAPI definition specifies all status codes and response objects used |  |  |
| Req. 48B | This includes success and errors |  |  |

## Exceptions (9.3)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 49A | For errors originating from the server the API definition must include all applicable http status codes |  |  |

## Security (9.4)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 50A | Where operations are access controlled the security scheme must be documented in the the OpenAPI definition |  |  |

## Features (9.5)
### Requirements
| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 17A | Get operation for features should include key feature properties of the features in the collection | :question: | Some parameters are defined, but not bbox and datetime |


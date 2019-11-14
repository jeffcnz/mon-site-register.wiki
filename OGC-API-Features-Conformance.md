
## Key
:x: Not Implemented  
:question: Partial Implementation  
:ballot_box_with_check:  Implemented, but no test script  
:heavy_check_mark:  Implemented and test script passes  

# Core
## API Landing Page (7.2)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 1A | GET operation on path / | :ballot_box_with_check: | Json and html response. |
| Req. 2A | Success gives status code 200| :ballot_box_with_check: |  |
| Req. 2B | Content has links to API definition, conformance and collections | :question: | Type and description fields are available, but links not yet implemented |

## API Definition (7.3)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 3A | All URI's support GET method | :ballot_box_with_check: |  |
| Perm. 1 | The api definition can be a subresource. | :ballot_box_with_check: | Definition at path /API  |
| Req. 4A | A GET request for an API document provides a document. | :question:  | Link from landing page not initiated and conformance not tested, but document available at least in html. |
| Rec. 1A | If Open API then should conform to requirements class.  | :question: | OpenAPI3 addin used, not tested. |

## Conformance Class Declaration (7.4)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 5A | GET operation on /conformance supported | :ballot_box_with_check: |  |
| Req. 6A | Successful operation gives a response code 200 | :ballot_box_with_check: |  |
| Req. 6B | Content conforms to schema | :x: |  |

## HTTP 1.1 (7.5)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 7A | Server conforms to HTTP1.1 | :ballot_box_with_check: | Built using Django |
| Req. 7B | For https server conforms to HTTP over TLS | :ballot_box_with_check: | Server supports TLS 1.2 |
| Rec. 2A | Server should support method HEAD for all that support GET | :ballot_box_with_check: | Default Django HEAD methods handled as GET |
| Perm. 2 | Servers may support other capabilities and status codes. |  |  |

## Unknown or invalid queries (7.6)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 8A | 400 response if invalid query parameter |  |  |
| Req. 9A | 400 response if invalid query parameter value |  |  |

## Web caching (7.7)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 3A | Entity tags and headers should be supported |  |  |


## Cross origin requests (7.8)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 4A | Cross origin requests should be supported |  |  |

## Encodings (7.9)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 5A | HTML encoding should be supported | :ballot_box_with_check: |  |
| Rec. 6A | GeoJSON encoding for features and feature collections should be supported | :ballot_box_with_check: |  |

## String Internationalisation (7.10)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 7A | The server should include information about the language of each string value |  |  |

## Coordinate Reference Systems (7.11)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 10A | All spatial geometries shall be in WGS 84 long/lat or WGS 84 long lat ellipsoidal height | :ballot_box_with_check:  | WGS 84 long/lat implemented |

## Link Headers (7.12)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 8A | Links included in the payload should also be included as link headers. |  |  |

## Feature Collections (7.13)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 11A | Get operation on  /collections supported | :ballot_box_with_check: |  |
| Req. 12A | Success of the get operation shall give a 200 status code | :ballot_box_with_check:  |  |
| Req. 12B | The response content shall conform with the schema | :x: |  |
| Req. 13A | The response shall have links to the document and the response in every other media type supported by the server. |  |  |
| Req. 13B | All links must have the rel and type link parameters |  |  |
| Rec. 9A | If other descriptive links exist the response should provide links to those resources. |  |  |
| Rec. 9B | The link type parameter should be provided for each link. |  |  |
| Rec. 9C | For resources describing a feature collection the links should be set in the links property of the object. |  |  |
| Rec. 9D | Description types. |  |  |
| Rec. 10A | The licence should be linked from each feature collection. |  |  |
| Rec. 10B | The licence may be in the top level links property of the response. |  |  |
| Rec. 10C | Links to different content types of the licence can be provided, html and text links should be provided. |  |  |
| Req. 14A | Available feature collections must be provided in the property collections |  |  |
| Perm. 3A | Servers may limit the number of items in collections |  |  |
| Req. 15A | Each feature collection must include an item for each supported encoding with a link to the resource. |  |  |
| Req. 15B | All links must have rel and type properties |  |  |
| Req. 16A | Each collection shall provide the extentas a BBox |  |  |
| Req. 16B | If a feature has multiple properties with spatial or temporal information the server can decide what property to use to determine the extent. |  |  |
| Rec. 11A | Only a single BBox and time interval should be provided unless it is important |  |  |
| Perm. 4A | Only spatial and temporal extents required, but other extents may be added |  |  |
| Perm. 4B | Spatial extents are in WGS84 and temporal in Gregorian Calendar. |  |  |
| Perm. 4C | Extensions may add reference systems to the extent. |  |  |

## Feature Collection (7.14)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 17A | Get operations shall be supported at the path /collections/{collectionid} | :ballot_box_with_check: | /collections/sites |
| Req. 17B | The parameter collections id is each feature in the collections response path |  |  |
| Req. 18A | A successful operation shall give a 200 code | :ballot_box_with_check: |  |
| Req. 18B | The content of the response shall be consistent with the response from the /collections response | :x: |  |

## Features (7.15)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 19A | Get operation on the path /collections/{collectionid}/items is supported | :x: | Functionality currently sits on /collections/sites |
| Req. 19B | The parameter collections id is each feature in the collections response path |  |  |
| Req. 20A | Result limit query is supported | :x: |  |
| Perm. 5A | The default limit values may be changed |  |  |
| Req. 21A | The response shall not contain more features that the limit requested |  |  |
| Req. 21B | Only first level items are counted in the limit, not nested info. |  |  |
| Perm. 6A | Less features may be returned. |  |  |
| Req. 22A | Bounding box queries are supported | :ballot_box_with_check: | Out of the box django rest GIS (modified name)  |
| Req. 23A | Only results intersecting the bbox shall be returned | :ballot_box_with_check: | Out of the box django rest GIS (modified name) |
| Req. 23B | If features have multiple spatial geometries the server decides which to use |  |  |
| Req. 23C | Features with no geometry shall be returned from a bounding box query |  |  |
| Req. 23D | The bbox is provided in 4 or 6 numbers | :ballot_box_with_check:  | 4 numbers |
| Req. 23E | The bbox shall use WGS84 | :ballot_box_with_check:  |  |
| Req. 23F | The coordinate values shall be in the extent of the CRS |  |  |
| Req. 24A | Datetime  queries are supported | :x: |  |
| Req. 25A | Only features having a temporal geometry intersecting the datetime query shall be returned |  |  |
| Req. 25B | The server decides which temporal property is relevant |  |  |
| Req. 25C | The datetime filter must return all features with no temporal geometry |  |  |
| Req. 25D | Temporal geometries are either values or intervals |  |  |
| Req. 25E | date-time syntax specification is met |  |  |
| Req. 25F | Open time ranges are denoted by either space or .. |  |  |
| Rec. 12A |  |  |  |
| Req. 26A |  |  |  |
| Req. 27A |  |  |  |
| Rec. 13A |  |  |  |
| Rec. 14A  |  |  |  |
| Rec. 15A  |  |  |  |
| Perm. 7A |  |  |  |
| Req. 28A |  |  |  |
| Req. 29A |  |  |  |
| Req. 30A |  |  |  |
| Req. 30B |  |  |  |
| Req. 31A |  |  |  |
| Req. 31B |  |  |  |

## Feature (7.16)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 32A |  |  |  |
| Req. 32B |  |  |  |
| Perm. 8A |  |  |  |
| Req. 33A |  |  |  |
| Req. 34A |  |  |  |
| Req. 34B |  |  |  |

# Encodings
## HTML (8.2)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 35A |  |  |  |
| Req. 36A |  |  |  |
| Rec. 16A |  |  |  |

## GeoJSON (8.3)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 37A |  |  |  |
| Req. 38A |  |  |  |
| Req. 38B |  |  |  |
| Req. 38C |  |  |  |

## GML Level 0 (8.4)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 39A |  |  |  |
| Req. 40A |  |  |  |
| Req. 40B |  |  |  |
| Req. 40C |  |  |  |
| Req. 41A |  |  |  |
| Req. 41B |  |  |  |
| Req. 41C |  |  |  |
| Req. 41D |  |  |  |

## GML Level 2 (8.5)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 42A |  |  |  |
| Req. 43A |  |  |  |
| Req. 44A |  |  |  |

# OpenAPI 3.0
## Basic (9.1)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 45A |  |  |  |
| Req. 46A |  |  |  |
| Req. 47A |  |  |  |

## Complete Definition (9.2)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 48A |  |  |  |
| Req. 48B |  |  |  |

## Exceptions (9.3)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 49A |  |  |  |

## Security (9.4)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 50A |  |  |  |

## Features (9.5)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 17A |  |  |  |


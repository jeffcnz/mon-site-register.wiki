# Core
## Key
:x: Not Implemented  
:question: Partial Implementation  
:ballot_box_with_check:  Implemented, but no test script  
:heavy_check_mark:  Implemented and test script passes  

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
| Req. 8A |  |  |  |
| Req. 9A |  |  |  |

## Web caching (7.7)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 3A |  |  |  |


## Cross origin requests (7.8)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 4A |  |  |  |

## Encodings (7.9)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 5A |  |  |  |
| Rec. 6A |  |  |  |

## String Internationalisation (7.10)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 7A |  |  |  |

## Coordinate Reference SYstems (7.11)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 10A |  |  |  |

## Link Headers (7.12)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Rec. 8A |  |  |  |

## Feature Collections (7.13)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 11A |  |  |  |
| Req. 12A |  |  |  |
| Req. 12B |  |  |  |
| Req. 13A |  |  |  |
| Req. 13B |  |  |  |
| Rec. 9A |  |  |  |
| Rec. 9B |  |  |  |
| Rec. 9C |  |  |  |
| Rec. 9D |  |  |  |
| Rec. 10A |  |  |  |
| Rec. 10B |  |  |  |
| Rec. 10C |  |  |  |
| Req. 14A |  |  |  |
| Perm. 3A |  |  |  |
| Req. 15A |  |  |  |
| Req. 15B |  |  |  |
| Req. 16A |  |  |  |
| Req. 16B |  |  |  |
| Req. 16B |  |  |  |
| Req. 16B |  |  |  |
| Req. 16B |  |  |  |
| Req. 16B |  |  |  |

## Unknown or invalid queries (7.6)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 8A |  |  |  |
| Req. 9A |  |  |  |

## Unknown or invalid queries (7.6)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 8A |  |  |  |
| Req. 9A |  |  |  |

## Unknown or invalid queries (7.6)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 8A |  |  |  |
| Req. 9A |  |  |  |

## Unknown or invalid queries (7.6)

| Reference | Summary | Status | Description |
|------------|-----------------|--------|---------------------------------------------------------|
| Req. 8A |  |  |  |
| Req. 9A |  |  |  |


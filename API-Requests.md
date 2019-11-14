# Using the API
## GET
Retrieve information as JSON or GEOJSON
### R
Using the [httr](https://cran.r-project.org/web/packages/httr/vignettes/quickstart.html) package you just need to provide the url to the service and retrieve the response.
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/items/"
response <- GET(url)
output <- content(response)
view(output)
```
Or for an individual site
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/items/1/"
response <- GET(url)
output <- content(response)
view(output)
```
Note if you miss the trailing / you will get an error

## POST
Adding new sites.  This requires a valid account with appropriate permissions.
### R
The [httr](https://cran.r-project.org/web/packages/httr/vignettes/quickstart.html) package provides the functionality.
Using basic authorisation.
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/items/"
user <- username
password <- password
json <-'{
        "type":"Feature",
        "geometry":{"type":"Point","coordinates":[176.8,-39.3]},
        "properties":{
            "site_name":"Test Post3",
            "site_identifiers":[{
                "identifier_name":"NAME1",
                "identifier":"123456"},
                                {
                "identifier_name":"NAME2",
                "identifier":"12345"}],
            "site_agencies":[{
                "agency_name":"AGENCY1",
                "website":"https://www.website.com",
                "from_date":"2010-01-01",
                "to_date":null}]
           }}'


# the verbose keyword is used to view the header information, it is not required.
response <- POST(url=url, authenticate(user, password), body=json, content_type_json(), encode = "json", verbose())
```
## Updating Records
**Note** : The Put and Patch methods are currently only implemented on the site data and the identifiers.  These methods do not work on the agency data currently.
Put is used to provide an updated record, all fields must have an entry (lists, eg multiple identifiers only need one entry, or the entry to update).  Patch only requires a limited data snippet, but it must contain the correct keys for the record.
### PUT

#### R
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/items/1/"
user <- username
password <- password
json <-'{
        "type":"Feature",
        "geometry":{"type":"Point","coordinates":[176.8,-39.3]},
        "properties":{
            "site_name":"Updated Name",
            "site_identifiers":[{
                "identifier_name":"NAME1",
                "identifier":"New_ID"}],
            "site_agencies":[{
                "agency_name":"AGENCY1",
                "website":"https://www.website.com",
                "from_date":"2010-01-01",
                "to_date":null}]
           }}'


# the verbose keyword is used to view the header information, it is not required.
response <- PUT(url=url, authenticate(user, password), body=json, content_type_json(), encode = "json", verbose())
```

### PATCH

#### R
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/items/1/"
user <- username
password <- password
# Just update the site name.
json <-'{
        "properties":{
            "site_name":"Another Updated Name",
           }}'


# the verbose keyword is used to view the header information, it is not required.
response <- PATCH(url=url, authenticate(user, password), body=json, content_type_json(), encode = "json", verbose())

# Just update an identifier.
json <-'{
        "properties":{
            "site_identifiers":[{
                "identifier_name":"NAME1",
                "identifier":"New_ID2"}],
           }}'

response <- PATCH(url=url, authenticate(user, password), body=json, content_type_json(), encode = "json", verbose())

```


# Response Codes.

| Response Code | Message | Explanation |
|:-------------:|----------------|-----------------------------------------------------------------------------------|
| 200 | OK | The Site has been updated in the database. |
| 201 | Created | The Site has been loaded to the database. |
| 400 | Bad Request|Something is wrong with the request, check that the json is formatted correctly and that the url is correct, including the trailing slash. |
| 500 | Internal Server Error | Something in the request isn't allowed.  Check the fields are correctly formatted, that the identifier isn't a duplicate and that the Agency name and Identifier are allowed. This interface doesn't allow the creation of new Agencies or Identifier types, this has to be done from the Administration pages. |
 

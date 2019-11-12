# Using the API
## GET
Retrieve information as JSON or GEOJSON
### R
Using the [httr](https://cran.r-project.org/web/packages/httr/vignettes/quickstart.html) package you just need to provide the url to the service and retrieve the response.
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/"
response <- GET(url)
output <- content(response)
view(output)
```

## POST
Adding new sites.  This requires a valid account with appropriate permissions.
### R
The [httr](https://cran.r-project.org/web/packages/httr/vignettes/quickstart.html) package provides the functionality.
Using basic authorisation.
```
library(httr)
url <- "http://localhost:8000/nzemn/collections/sites/"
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
response <- POST(url=url, authenticate(user, password), body=json4, content_type_json(), encode = "json", verbose())
```
# Response Codes.

| Response Code | Message | Explanation |
|:-------------:|----------------|-----------------------------------------------------------------------------------|
| 201 | Created | The Site has been loaded to the database. |
| 400 | Bad Request|Something is wrong with the request, check that the json is formatted correctly. |
| 500 | Internal Server Error | Something in the request isn't allowed.  Check the fields are correctly formatted, that the identifier isn't a duplicate and that the Agency name and Identifier are allowed. This interface doesn't allow the creation of new Agencies or Identifier types, this has to be done from the Administration pages. |
 
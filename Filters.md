# API Filters
To implement any of the filters on the register add a ? and the filter string.  Filters can be joined using &

```
.../nzemn/collections/sites/items?bbox=175,-40,179,-39
# or joining filters
.../nzemn/collections/sites/items?bbox=175,-40,179,-39&name=River
```

## Bounding Box
The filter string consists of bbox= and then 4 comma seperated values which are, in order, minimum longitude, minimum latitude, maximum longitude, maximum latitude.  If invalid parameters are provided to the bounding box then it will return a 400 Bad Request error.

```
.../nzemn/collections/sites/items?bbox=175,-40,179,-39
```

## Date Range
The filter string consists of datetime= and then either a datetime, or a datetime interval (two datetimes seperated by a /.  One of the datetimes in an interval can be left blank, or denoted with ..
The datetime format should be in ISO format, but some leniancy is allowed.  Times must be provided.
The returned results will be sites where the provided dates are within the range for an agency at the site, combined with sites with no agencies specified.

```
# Sites operating on 4 June 2019
.../nzemn/collections/sites/items?datetime=2019-06-04T00:00:00Z

# Sites operating between 1 January 2006 and 1 January 2008
.../nzemn/collections/sites/items?datetime=2006-01-01T00:00:00Z/2008-01-01T00:00:00Z

# Sites operating before 1 January 2008
.../nzemn/collections/sites/items?datetime=/2008-01-01T00:00:00Z

# Sites operating before 1 January 2008 (alternative syntax)
.../nzemn/collections/sites/items?datetime=../2008-01-01T00:00:00Z

# Sites operating after 1 January 2006
.../nzemn/collections/sites/items?datetime=2006-01-01T00:00:00Z/

# Sites operating after 1 January 2006 (alternative syntax)
.../nzemn/collections/sites/items?datetime=2006-01-01T00:00:00Z/..
```

## Site Names
The filter string consists of name= and then a string to be contained in the site name.  The search string is case insensitive

```
# Sites with River in the site name.
.../nzemn/collections/sites/items?name=River
```

## Agencies
The filter string consists of agency= and then the name of the agency to search for.  This is an exact match and case sensitive.

```
# Sites with and agency of NIWA.
.../nzemn/collections/sites/items?agency=NIWA
```

## Pagination
The number of results returned can be limited using a limit keyword, if more results are available additional sets of results can be accessed using an offset.  Where available links to the next and previous sets of results are returned with the data.
```
# The first 10 results
.../nzemn/collections/sites/items?limit=10

# If there were more than 10 available then the next 10 would be given using
.../nzemn/collections/sites/items?limit=10&offset=10
```

## Format
While not strictly a filter the format of the response can be changed by using the format= keyword.  Currently only json and html are valid formats.
```
# The results in html format
.../nzemn/collections/sites/items?format=html

# The results in json format
.../nzemn/collections/sites/items?format=json
```
# Publish nexml files to the web (defunct)

These functions published nexml files to figshare through the
`rfigshare` package. That package has been archived on CRAN, so both
functions are defunct and now always raise an error. To publish a nexml
file, write it with
[`nexml_write()`](https://docs.ropensci.org/RNeXML/reference/nexml_write.md)
and upload it to a data repository directly.

## Usage

``` r
nexml_publish(...)

nexml_figshare(...)
```

## Arguments

- ...:

  ignored

## Value

None. These functions always raise an error.

# taxize nexml

Check taxonomic names against the specified service and add appropriate
semantic metadata to the nexml OTU unit containing the corresponding
identifier.

## Usage

``` r
taxize_nexml(
  nexml,
  type = c("ncbi", "itis", "col", "gbif", "ott", "fb", "slb"),
  warnings = TRUE,
  ...
)
```

## Arguments

- nexml:

  a nexml object

- type:

  the taxonomic authority to use. One of `ncbi`, `itis`, `col`, `gbif`,
  `ott`, `fb` (FishBase), or `slb` (SeaLifeBase).

- warnings:

  should we show warning messages if no match can be found?

- ...:

  additional arguments to
  [`taxadb::get_ids()`](https://rdrr.io/pkg/taxadb/man/get_ids.html),
  such as `version`

## Details

Names are looked up with the `taxadb` package, which reads the data over
the internet by default. Use
[`taxadb::td_download()`](https://rdrr.io/pkg/taxadb/man/td_download.html)
to keep a local copy, which is faster for repeated use and works
offline.

## Examples

``` r
if (FALSE) { # \dontrun{
data(bird.orders)
birds <- add_trees(bird.orders)
birds <- taxize_nexml(birds, "NCBI")
} # }
```

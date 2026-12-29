# Get the member states of polymorphic and uncertain states

Lists which states make up each polymorphic or uncertain state defined
in a nexml object.
[`get_characters()`](https://docs.ropensci.org/RNeXML/reference/get_characters.md)
returns only the symbol of such a state, for example `"1 and 0"`, which
does not reliably identify its members.

## Usage

``` r
get_state_members(nex)
```

## Arguments

- nex:

  a nexml object

## Value

a data.frame with one row for each member of each polymorphic or
uncertain state set, and no rows if none are defined. The columns are

- `characters`, `states`: the ids of the characters block and the states
  block in which the state set is defined

- `state`: the id of the polymorphic or uncertain state set

- `symbol`, `label`: the symbol and label of the state set

- `state.type`: either `"polymorphic"` or `"uncertain"`

- `member`: the id of the member state

- `member_symbol`, `member_label`: the symbol and label of the member
  state

- `member_type`: `"standard"`, or `"uncertain"` or `"polymorphic"` if
  the member is itself a state set

Symbols and labels are of type character, and are `NA` if not available.

## Details

NeXML allows an uncertain state set to be a member of a polymorphic
state set. Such members are returned as they are, and not expanded.
Their own members are given in the rows with the respective value of
`state`.

States are defined independently of characters, and several characters
can use the same states. To find the characters, join by the ids of the
states block, see examples.

## See also

[`get_characters()`](https://docs.ropensci.org/RNeXML/reference/get_characters.md)
with `include_state_types = TRUE` for finding which cells of the
character matrix are polymorphic or uncertain.

## Examples

``` r
f <- system.file("examples", "ontotrace-result.xml", package="RNeXML")
nex <- read.nexml(f)
members <- get_state_members(nex)
members[, c("symbol", "state.type", "member_symbol", "member_label")]
#>    symbol  state.type member_symbol member_label
#> 1 1 and 0 polymorphic             1      present
#> 2 1 and 0 polymorphic             0       absent
#> 3 1 and 0 polymorphic             1      present
#> 4 1 and 0 polymorphic             0       absent

# which characters use these states?
chars <- get_level(nex, "characters/format/char")
merge(chars[, c("characters", "states", "char", "label")],
      members[, c("characters", "states", "state", "member")],
      by = c("characters", "states"))
#>                             characters                                states
#> 1 78a03b88-2c5b-4cb2-aa4a-0f3b2fecd690 s99d94a8b-9bab-4b56-990a-a3fcc85900f4
#> 2 78a03b88-2c5b-4cb2-aa4a-0f3b2fecd690 s99d94a8b-9bab-4b56-990a-a3fcc85900f4
#> 3 78a03b88-2c5b-4cb2-aa4a-0f3b2fecd690 sa75ef9ac-e74e-4015-846d-27d793868951
#> 4 78a03b88-2c5b-4cb2-aa4a-0f3b2fecd690 sa75ef9ac-e74e-4015-846d-27d793868951
#>             char                                           label
#> 1 UBERON_2001788                                   pelvic splint
#> 2 UBERON_2001788                                   pelvic splint
#> 3 UBERON_2002002 anterior distal serration of pectoral fin spine
#> 4 UBERON_2002002 anterior distal serration of pectoral fin spine
#>                                   state           member
#> 1 s46f96668-07c6-4332-9851-cbfcca97dd66 UBERON_2001788_1
#> 2 s46f96668-07c6-4332-9851-cbfcca97dd66 UBERON_2001788_0
#> 3 sb2d18260-c1f3-4bfe-bfa5-c3d7fb69c9ce UBERON_2002002_1
#> 4 sb2d18260-c1f3-4bfe-bfa5-c3d7fb69c9ce UBERON_2002002_0
```

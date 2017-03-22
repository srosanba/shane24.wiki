## Changes

With Github's change to CommonMark as the renderer of choice for markdown files, the following changes will be necessary in your markdown files.

### Sublists

For unordered lists, things still work as before. You indent two spaces for each sublevel that you want to see.

```
* first level
  * second level
  * more second
    * third level
* next item
* final item
```

* first level
  * second level
  * more second
    * third level
* next item
* final item

For ordered lists, two spaces **used to work**. 

```
1. first level
  1. second level
  1. more second
    1. third level
1. next item
1. final item
```

Unfortunately, with the new renderer, the above markdown produces an ordinary list.

1. first level
  1. second level
  1. more second
    1. third level
1. next item
1. final item

The workaround is to put three spaces for each level. The logic is that the text "first level" is indented three spaces (numeral, period, space), so subitems of "first level" need to be indented three spaces.

```
1. first level
   1. second level
   1. more second
      1. third level
1. next item
1. final item
```

1. first level
   1. second level
   1. more second
      1. third level
1. next item
1. final item

## Relative URLs

Relative URLs still work, unless they have spaces in them. This will **not** work.

`[Getting Started]{Getting Started)`

However, this **will** work.

`[Getting Started]{Getting-Started)`

Note the addition of the dash. Github replaces spaces with dashes when constructing URLs. Github does some other substitutions for certain special characters (e.g., `[` becomes `%5B`). The **safest approach** seems to be to copy the tail end of the relative URL directly from the address bar. Note that what you see is not actually what you get. The address bar converts `%5B` to `[` when rendering the URL. Actually use Copy/Paste to achieve desired results.
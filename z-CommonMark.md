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

The workaround is to put three spaces for each level. The logic is that the list content is indented three spaces (numeral 1, period, space), so subitems need to be indented three spaces as well.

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

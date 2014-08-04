## Status

The status of this page is: pre-alpha (?)

## See also

* [Permissions tagged examples](https://github.com/JATS4R/elements/blob/gh-pages/permissions.md)
* [Issues - permissions label](https://github.com/JATS4R/elements/labels/permissions)

## Recommendations

[This is still up for discussion -- see issue #2]

If a license is defined by a URI (as are CC licenses), the instance document must put this URL into the @xlink:href on the appropriate element. This should be the sole place that a machine (or anyone) should need to look for the license URI.

A good example:  [PeerJ permissions](https://github.com/JATS4R/elements/blob/gh-pages/permissions.md#peerj)

If the license does not have a canonical, persistent, published URI that identifies it, then the \<license>
element *should not have* an @xlink:href attribute.  Links to human-readable license documents should *only*
appear within the \<license-p> elements.

### Multiple licenses for different components

See the [Open Book Publisher's example](https://github.com/JATS4R/elements/blob/gh-pages/permissions.md#open-book-publishers) and issue #5.
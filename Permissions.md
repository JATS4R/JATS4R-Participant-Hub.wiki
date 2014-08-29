## Status

The status of this page is: pre-alpha (?)

## See also

* [Permissions tagged examples](https://github.com/JATS4R/elements/blob/gh-pages/permissions.md)
* [Issues - permissions label](https://github.com/JATS4R/elements/labels/permissions)

## Recommendations

[This is still up for discussion -- see issue #2]

If a license is defined by a URI (as are CC licenses), the instance document must put this URI into the @xlink:href on the \<license> element within \<permissions>. This should be the sole place that a machine (or anyone) should need to look for the license URI.

If the license does not have a canonical, persistent, published URI that identifies it, then the \<license>
element *should not have* an @xlink:href attribute.  Links to human-readable license documents should *only*
appear within the \<license-p> elements.

### Multiple licenses for different components

[See the [Open Book Publisher's example](https://github.com/JATS4R/elements/blob/master/permissions.md#open-book-publishers) and [issue #8](https://github.com/JATS4R/elements/issues/8).]

For multipart documents, the metadata associated with any \<permissions> element is considered to be inherited by all of the child parts, unless a given part has its own \<permissions> element.  If the child has a \<permissions>, then that element must be complete, and won't inherit any of the metadata (copyright or license) from the parent.  This is illustrated in the following example.

```xml
<book>
  <book-meta>
    ...
    <!-- The top-level permissions apply to the book as a whole, and any of its parts, unless
      a part has its own permissions element. -->
    <permissions>
      <copyright-statement>Margaret Harper Mills and Warwick Gould, CC BY-NC-ND</copyright-statement>
      <copyright-year>2013</copyright-year>
      <license xlink:href="http://creativecommons.org/licenses/by-nc-nd/4.0/"/>
        <license-p>This volume is published under ...</license-p>
      </license>
    </permissions>
  </book-meta>
  <front-matter>...</front-matter>
  <book-body>
    <book-part id="ch1" book-part-type="chapter">
      <book-part-meta>
        ...
        <!-- This book part is published under a different copyright, and so needs its own
          permissions element. -->
        <permissions>
          <copyright-statement>Warwick Gould, CC BY-NC-ND 4.0</copyright-statement>
          <copyright-year>2013</copyright-year>
          <!-- Even though the license URI is the same as that for the book, it must be repeated,
            otherwise this part would be considered to be "all rights reserved". -->
          <license xlink:href="http://creativecommons.org/licenses/by-nc-nd/4.0/"/>
            <license-p>This chapter is published under ...</license-p>
          </license>
        </permissions>
      </book-part-meta>
      
      <body>
        ...
        <fig id="fig1">
          <label>Fig. 1</label>
          <caption>...</caption>
          <!-- This particular image is also published under a different copyright, and is, in
            fact, all rights reserved. -->
          <permissions>
            <copyright-statement>The National Portrait Gallery, London. All rights 
              reserved</copyright-statement>
            <copyright-year>2013</copyright-year>
            <!-- Note:  no license element here:  all rights reserved. -->
          </permissions>
          <graphic xlink:href="images/fig1"/>
        </fig>
        ...
      </body>
    </book-part>
  </book-body>
  <book-back>...</book-back>
</book>
```
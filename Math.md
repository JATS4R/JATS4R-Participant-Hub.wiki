## Status

The status of this page is: draft recommendation.

## See also

* [Math tagged examples](https://github.com/JATS4R/elements/blob/master/math.md)
* [Math related GitHub issues](https://github.com/JATS4R/elements/issues?q=is%3Aopen+is%3Aissue+label%3Amath)

## Recommendations

1. All math expressions should be tagged in an [&lt;inline-formula>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-inline-formula) element (for expressions within the flow of text) or a [&lt;disp-formula>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-disp-formula) element (for display equations).
2. There should be one and only one expression tagged in each &lt;inline-formula> and &lt;disp-formula>.
3. All math should be supplied as markup&#x2015;either as [&lt;tex-math>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-tex-math), [&lt;mml:math>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-mml-math), or plain JATS markup. 
4. Images of the math may be supplied along with the markup, but they should be included in an 
  [&lt;alternatives&gt;](http://jatspan.org/niso/publishing-1.1d1/#p=elem-alternatives) element within 
  &lt;inline-formula> or &lt;disp-formula>. 
5. Standardize insertion of TeX math. Each publisher wants it differently. Here are 3 examples: 

    `<tex-math><![CDATA[...]]></tex-math>`

    `<tex-math><![CDATA[$$...$$]]></tex-math>`

    `<tex-math><?CDATA...?></tex-math>`

    Best to have an agreed form so that browsers can render the TeX natively.

6. Add element to capture TeX definitions used by author, e.g. 

    `<tex-defs>`

    `\def\rmi{{\rm i}}`

    `...`

    `\def\rme{{\rm e}}`

    `</tex-defs>`

    The element would go at the start of  "article-meta", so that even the title can include author macros.


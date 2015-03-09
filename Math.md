## Status

The status of this page is: draft recommendation.

## See also

* [Math tagged examples](https://github.com/JATS4R/elements/blob/master/math.md)
* [Math related GitHub issues](https://github.com/JATS4R/elements/issues?q=is%3Aopen+is%3Aissue+label%3Amath)

## Basic recommendations

All mathematical expressions should be enclosed in an 
[&lt;inline-formula>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-inline-formula) element (for 
expressions within the flow of text) or a 
[&lt;disp-formula>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-disp-formula) element (for display 
equations).

For example, an inline fraction might be tagged as follows

```xml
The number of reservoir holes for this pattern is 
<inline-formula id='M1'><tex-math>\frac{5}{4}</tex-math></inline-formula>.
```

There should be one and only one expression tagged in each &lt;inline-formula> and &lt;disp-formula>.
That is, &lt;inline-formula&gt; and &lt;disp-formula&gt; must contain one &lt;tex-math&gt; or one 
&lt;mml:math&gt; or one [&lt;alternatives&gt;](http://jatspan.org/niso/publishing-1.1d1/#p=elem-alternatives). 
If &lt;alternatives&gt; is used, each representation within it should be correct and complete and be 
logically equivalent. There is no explicit or implied preferred representation within &lt;alternatives&gt;.

All math should be supplied as markup―either as 
[&lt;tex-math>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-tex-math) or 
[&lt;mml:math>](http://jatspan.org/niso/publishing-1.1d1/#p=elem-mml-math). Images of the math may be 
supplied along with the markup, but they should be included in an &lt;alternatives&gt; element within 
&lt;inline-formula> or &lt;disp-formula>. 


## TeX math

The content of the \<tex-math> element should be math-mode LaTeX, *without* the delimiters that are normally used to switch into / out of math mode (`\\[...\\]`, `\\(...\\)`, `$$...$$`, etc.). For example:

```xml
<disp-formula>
  <tex-math id='M1'>a = b</tex-math>
</disp-formula>
```

> ***Rationale:*** the TeX enclosed in the \<tex-math> element is only used within JATS articles to produce mathematics, so specifying that the content is in math-mode precludes ambiguities that could arise if more general-purpose TeX structures were included (such as, for example, commands to produce tables of contents).

The only exception to this is that a subset of the LaTeX environments can be used to wrap the entire contents. (These are normally not permitted in math-mode.) These are typically used to specify alignment for multi-line equations.  These are of the form `\begin{XXX} ... \end{XXX}`. Those environments that are permitted by MathJax are also allowed within the \<tex-math> element; see [MathJax TeX and LaTeX Support - Environments](http://docs.mathjax.org/en/latest/tex.html#environments) for a list. For example:

```xml
<disp-formula>
  <tex-math id='M1'>
    \begin{align*}
      x^2 + y^2 &amp; = 1\\
      x         &amp; = \sqrt{1-y^2}
    \end{align*}
  </tex-math>
</disp-formula>
```

Note that XML CDATA sections can be used to aid in embedding TeX markup within the XML of a JATS document.  This obviates the need to use escape sequences such as `&amp;` for an ampersand. Using a CDATA section, the previous example would appear as follows.

```xml
<disp-formula>
  <tex-math id='M1'><![CDATA[
    \begin{align*}
      x^2 + y^2 & = 1\\
      x         & = \sqrt{1-y^2}
    \end{align*}
  ]]></tex-math>
</disp-formula>
```

### TeX math macro definitions

TeX macros can be defined in a \<custom-meta> element, with the \<meta-name> element value set to "tex-math-definitions". For example:

```xml
<article-meta>
  ...
  <custom-meta>
    <meta-name>tex-math-definitions</meta-name>
    <meta-value>
      \def\rmi{{\rm i}}
      \def\rme{{\rm e}}
    </meta-value>
  </custom-meta>
</article-meta>
```

The macros defined within this element could then be used in any TeX equation within the article.




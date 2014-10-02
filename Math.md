## Status

The status of this page is: draft recommendation.

## See also

* [Math tagged examples](https://github.com/JATS4R/elements/blob/master/math.md)
* [Issues - equation label](https://github.com/JATS4R/elements/issues?q=is%3Aopen+is%3Aissue+label%3Aequation)

## Recommendations

# All math expressions should be tagged in an <inline-formula> element (for expressions within the flow of text) or a <disp-formula> element (for display equations).
# There should only be one expression tagged in any  <inline-formula> or <disp-formula>.
# All math should be supplied as markup---either as <tex-math>, <mml:math xmlns:mml="http://www.w3.org/1998/Math/MathML">. 
# Images pf the math may be supplied along with the markup, but they should be included in an <alternatives> element within <inline-formula> or <disp-formula>. (see [JATS documentation - <alternatives>](http://jats.nlm.nih.gov/archiving/tag-library/1.1d1/?elem=alternatives)



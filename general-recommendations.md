# Draft general recommendations

See also the [GitHub issues](https://github.com/JATS4R/elements/labels/general-recommendations)


## Specifying conformance to JATS4R recommendations

Documents (articles) that conform to the JATS4R recommendations should include an `xml-model` XML 
processing instruction, prior to the opening tag of the document element, that identifies the 
particular version of the schema to which the document adheres.

For example, 

```xml
<?xml-model href="http://jats4r.org/schema/0.1/jats4r.sch" 
    schematypens="http://purl.oclc.org/dsdl/schematron" title="JATS4R 0.1"?>
```


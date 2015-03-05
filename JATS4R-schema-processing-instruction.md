The status of this page is: stub.

## See also 

* [GitHub issue #10 - JATS4R tag: how should documents self-identify that they conform?](https://github.com/JATS4R/elements/issues/10)


## Recommendations
Articles that conform to the JATS4R recommendations should include an `xml-model` XML processing instruction, prior to the opening tag of the document element, that identifies the particular version of the schema to which the document adheres.

For example, 

```xml
<?xml-model href="http://jats4r.org/schematron/jats4r-0.1.sch" 
    schematypens="http://purl.oclc.org/dsdl/schematron" title="JATS4R 0.1"?>
```


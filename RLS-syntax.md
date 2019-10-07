A valid RLS program is composed by at most one base declaration, and zero or more prefix declarations, source declarations, and statement declarations.

## Preliminaries

We use [IRIREF](https://www.w3.org/TR/turtle/#grammar-production-IRIREF) (without [UCHAR](https://www.w3.org/TR/turtle/#grammar-production-UCHAR) characters at the moment), and [PrefixedName](https://www.w3.org/TR/turtle/#grammar-production-PrefixedName) definitions from [RDF Turtle 1.1](https://www.w3.org/TR/turtle). Note that these correspond to [IRI_REF](https://www.w3.org/TR/rdf-sparql-query/#rIRI_REF), and [PrefixedName](https://www.w3.org/TR/rdf-sparql-query/#rPrefixedName) definitions from [SPARQL Query Language for RDF](https://www.w3.org/TR/rdf-sparql-query/) respectively.

An IRI is an IRIREF or a PrefixedName

```
IRI ::= IRIREF | PrefixedName
```

Example 1: The following are valid iris
```
<http://www.w3.org/2000/01/rdf-schema#>
<https://query.wikidata.org/>
rdfs:subClassOf
```

## Preliminaries

We use [IRIREF](https://www.w3.org/TR/turtle/#grammar-production-IRIREF) (without [UCHAR](https://www.w3.org/TR/turtle/#grammar-production-UCHAR) characters at the moment), [PrefixedName](https://www.w3.org/TR/turtle/#grammar-production-PrefixedName), and [PNAME_NS](https://www.w3.org/TR/turtle/#grammar-production-PNAME_NS) definitions from [RDF Turtle 1.1](https://www.w3.org/TR/turtle). Note that these correspond to [IRI_REF](https://www.w3.org/TR/rdf-sparql-query/#rIRI_REF), [PrefixedName](https://www.w3.org/TR/rdf-sparql-query/#rPrefixedName), and [PNAME_NS](https://www.w3.org/TR/rdf-sparql-query/#rPNAME_NS) from [SPARQL Query Language for RDF](https://www.w3.org/TR/rdf-sparql-query/) respectively. PrefixedNames are resolved following the [Internationalized Resource Identifiers (IRIs)](https://www.ietf.org/rfc/rfc3987.txt) protocol.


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

## RLS program
A valid RLS program is composed by at most one base declaration at the begining of the file, zero or more prefix declarations, zero or more source declarations, and zero or more statement declarations, in that order.

```
PROGRAM ::= BASE? PREFIX* SOURCE* STATEMENT*
```

### Base Declaration
Base declarations can occur at most once at the beginning of the document using the keyword **@base**. Please note the *dot* at the end of the declaration.

```
base ::= '@base' IRIREF '.'
```
More than once base declaration will result in a parser error.

## Prefix Declarations
Prefix declarations ocurr after base declaration if defined, and before source declarations and statement declarations. They use the keyword **@prefix**.

```
prefix ::= '@prefix' PNAME_NS?':' IRIREF '.'
```

Example 2: The following are valid prefix declarations
```
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix wdqs: <https://query.wikidata.org/> .
```

More than once prefix declaration using the same prefix will result in a parser error.

## Source declarations
* TODO

## Statement declaration
A statement declaration can be a fact or a rule.

```
STATEMENT ::= FACT | RULE
```

### FACT
Ground atom.

```
FACT ::= PREDICATENAME '(' GROUNDTERMS ')' '.'
```

Example 3: The following are valid facts
```
location(germany,europe).

@prefix wdqs: <https://query.wikidata.org/> .
```


#### PREDICATENAME
A PREDICATENAME can be an IRI or a PREDNAME. A PREDNAME is any alphanumeric character that starts with a letter.

```
PREDICATENAME ::= IRI | PREDNAME
PREDNAME ::= [a-zA-Z][a-zA-Z0-9]\*
```

#### GROUNDTERMS
One or more comma separated GROUNDTERMs A GROUNDTERM is a IRI, NumericLiteral, or RDFLiteral.

```
GROUNDTERMS ::= GROUNDTERM (',' GROUNDTERM)*
GROUNDTERM ::= IRI | NumericLiteral | RDFLiteral
```



### (Existential) Rule declaration
An existential rule is a Datalog rule with zero or more existentially quantified variables in the head. We support negated atoms in the body.

```
RULE ::= HEAD ':-' BODY '.'
```
TODO

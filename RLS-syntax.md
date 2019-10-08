TODO: make coherent examples

## Introduction
RLS (abbreviation for rules) is a language for representing existential rules, and facts.

This document defines a textual RLS syntax, which is used as (one) input format in VLog4j.

## Preliminaries

### Preliminaries from Logic
Term, (existential and universal) Variable, (Ground) Term, (Ground) Atom, (we avoid the word Literal to avoid confusion with RDFLiterals), Fact, and Rule are defined as usual. We refer the user to the books [Foundations of Databases](http://webdam.inria.fr/Alice/), and  [Logic for Computer Science](https://dl.acm.org/citation.cfm?id=2842838) for standard definitions and semantics.

### Preliminaries from the Semantic Web
We use [IRIREF](https://www.w3.org/TR/turtle/#grammar-production-IRIREF) (without [UCHAR](https://www.w3.org/TR/turtle/#grammar-production-UCHAR) characters at the moment), [PrefixedName](https://www.w3.org/TR/turtle/#grammar-production-PrefixedName), and [PNAME_NS](https://www.w3.org/TR/turtle/#grammar-production-PNAME_NS) definitions from [RDF Turtle 1.1](https://www.w3.org/TR/turtle). Note that these correspond to [IRI_REF](https://www.w3.org/TR/rdf-sparql-query/#rIRI_REF), [PrefixedName](https://www.w3.org/TR/rdf-sparql-query/#rPrefixedName), and [PNAME_NS](https://www.w3.org/TR/rdf-sparql-query/#rPNAME_NS) from [SPARQL Query Language for RDF](https://www.w3.org/TR/rdf-sparql-query/) respectively. PrefixedNames are resolved following the [Internationalized Resource Identifiers (IRIs)](https://www.ietf.org/rfc/rfc3987.txt) protocol.

An IRI is an IRIREF or a PrefixedName
```
IRI                    ::= IRIREF | PrefixedName
```

Example 1: The following are valid iris
```
<http://www.w3.org/2000/01/rdf-schema#>
<https://query.wikidata.org/>
rdfs:subClassOf
```

## RLS program
A valid RLS program is composed by at most one base declaration at the beginning of the file, zero or more prefix declarations, zero or more source declarations, and zero or more statement declarations, in that order.

```
PROGRAM                ::= BASE? PREFIX* SOURCE* STATEMENT*
```

### Base Declaration
Base declarations can occur at most once at the beginning of the document using the keyword **@base**. Please note the *dot* at the end of the declaration. More than once base declaration will result in ParsingErrors.
```
base ::= '@base' IRIREF '.'
```

## Prefix Declarations
Prefix declarations occur after base declaration if defined, and before source declarations and statement declarations. They use the keyword **@prefix**. Using the same PNAME_NS more than once will result in ParsingErrors.
```
prefix                 ::= '@prefix' PNAME_NS?':' IRIREF '.'
```

Example 2: The following are valid prefix declarations
```
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix wdqs: <https://query.wikidata.org/> .
```



## Source declarations
* TODO

## Statement declaration
A statement declaration can be a fact or a rule.

```
STATEMENT              ::= FACT | RULE
```

### FACT
A FACT is composed by a PREDICATENAME and a list of one or more GROUNDTERMs. A PREDICATENAME can be an IRI or a PREDNAME. A PREDNAME is any alphanumeric character that starts with a letter. A GROUNDTERM is a IRI, NumericLiteral, or RDFLiteral.

```
FACT                   ::= PREDICATENAME '(' GROUNDTERMS ')' '.'
PREDICATENAME          ::= IRI | PREDNAME
PREDNAME               ::= [a-zA-Z][a-zA-Z0-9]*
GROUNDTERMS            ::= GROUNDTERM (',' GROUNDTERM)*
GROUNDTERM             ::= IRI | NumericLiteral | RDFLiteral
```

Example 3: The following are valid facts
```
location(germany,europe) .
doidId("DOID:162") .
```


### (Existential) Rule
A RULE is composed by a non-empty HEAD and a non-empty BODY. The HEAD is a comma separated list of POSITIVEATOMS, while the BODY is a comma separated list of ATOMS. An ATOM is a POSITIVEATOM or a NEGATIVEATOM. A NEGATIVEATOM is a POSITIVEATOM that is preceded by a '~'. A POSITIVEATOM is composed by a PREDICATENAME (the same as before) and a comma separated list of at least one TERM. TERMs are GROUNDTERMs or VARIABLEs. A VARIABLE can be (1) an EXISTENTIALVARIABLE, VARNAME preceded by '!', or (2) an UNIVERSALVARIABLE, VARNAME preceded by a '?'. A VARNAME is any alphanumeric character that starts with a letter. 


```
RULE                   ::= HEAD ':-' BODY '.'
HEAD                   ::= POSITIVEATOM (',' POSITIVEATOM)*\
BODY                   ::= ATOM (',' ATOM)*
ATOM                   ::= POSITIVEATOM | NEGATIVEATOM
NEGATIVEATOM           ::= '~' POSITIVEATOM
POSITIVEATOM           ::= PREDICATENAME '(' TERMS ')'
TERMS                  ::= TERM (',' TERM)*
TERM                   ::= VARIABLE | GROUNDTERM
VARIABLE               ::= EXISTENTIALVARIABLE | UNIVERSALVARIABLE
EXISTENTIALVARIABLE    ::= '!' VARNAME
UNIVERSALVARIABLE      ::= '?' VARNAME
VARNAME                ::= [a-zA-Z][a-zA-Z0-9]*
```

Example 4: The following are valid rules
```
locatedIn(?X,?Y) :- location(?X,?Y) .
locatedIn(?X,?Z) :- locatedIn(?X,?Y), locatedIn(?Y,?Z) .
address(?Uni, ?Street, ?ZIP, ?City) :- streetAddress(?Uni, ?Street, ?ZIP, ?CityName), zipLocation(?ZIP, ?City) .
```

The scope of a VARNAME is the rule where it appears.
A VARNAME can be EXISTENTIALVARIABLE XOR UNIVERSALVARIABLE in the rule.
EXISTENTIALVARIABLE can occur only in the HEAD.
Multiple occurences of the same VARNAME are allowed only if they follow the previous criteria.
Other cases will result in ParsingErrors.

Example 5: The following are NOT valid rules
```
locatedIn(?X,!Y) :- location(?X,?Y) .
locatedIn(?X,?Z) :- locatedIn(?X,!Y), locatedIn(?Y,?Z) .
```


#### New Rule Syntax
*   People hard used upper case letters to differenciate variables from ground terms
*   We believe that '!' and '?' can be used instead of uppercase letters
*   And to differenciate existential from universal variables respectively
*   (Some user interaction experiments would be necesary, but we don't do it)
*   Maybe this could be in the introduction

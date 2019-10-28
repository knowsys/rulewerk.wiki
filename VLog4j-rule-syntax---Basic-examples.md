Motivation:
* We are looking for a easier way to facilitate the adoption of rules.
* People hard used upper case letters to differentiate variables from ground terms
* We believe that '!' and '?' can be used instead of uppercase letters to represent existentially and universally quantified variables respectively.

See also:
* [VLog4j rule syntax by examples](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-by-examples), where we describe our [Doid Example](https://github.com/knowsys/vlog4j/blob/master/vlog4j-examples/src/main/data/input/doid.rls) in detail.
* The [VLog4j rule syntax grammar](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-grammar)

-----

Example 1. Symmetric transitive closure: Let `G` be a binary predicate. The next code computes the symmetric transitive closure of `G`.
```
T(?X,?Y) :- G(?X,?Y) .
T(?Y,?X) :- T(?X,?Y) .
T(?X,?Z) :- G(?X,?Y),T(?Y,?Z) .
```
Please note:
* Rules are of the form `head literals :- body literals .` 
* Universally quantified variables are prefixed with a question mark `?`. It is not important if a variable name starts with an uppercase letter anymore.
* Rules ends with a *dot*. This allows us to write rules in multiple lines.
* We ignore spaces, tabs, and new lines.
* Last rule is equivalent to:
```
T(?x,?z) :- G(?x,?y), 
            T(?y,?z) .
```

-----

Example 2. Existential Rules: Let's assume that every instance of type `Person` has a mother that is also an instance of Person. 
```
hasMother(?X,!Y),Person(!Y) :- Person(?X) .
```
Please note:
* We differentiate existentially quantified variables from universally quantified variables by using an exclamation mark (`!`) instead of a question mark as a prefix. We believe that this feature facilitate the process of writing rules. It also enables the detection of syntax errors at parsing time.

-----

Example 3. Negation
VLog and VLog4j implement stratified negation. Let's assume that every major of a city that is not a cat, is a person.
```
person(?X) :- majorOf(?X,?Y),city(?Y),~cat(?X) .
```
Please note:
* We use the prefix `~` to indicate that a Literal is negated.
* All variables in negated literals have to be bound. If a variable can not be bounded, then VLog and VLog4j throw an exception.

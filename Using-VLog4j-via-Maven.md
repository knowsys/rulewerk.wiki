Project [vlog4j-example](https://github.com/knowsys/vlog4j-example) shows a simple example of how VLog4j can be used via Maven. It is a skeleton projects that includes dependencies to all VLog4j modules in its pom.xml file. In order to use VLog4j, you simply need to extend this project with your own code using Java 1.8 or above.

The current release of VLog4j is version 0.5.0. This version number is declared inside `<properties></properties>` in the pom.xml file of project [vlog4j-example](https://github.com/knowsys/vlog4j-example):
```
<vlog4jVersion>0.5.0</vlog4jVersion>
```

The pom.xml file of project [vlog4j-example](https://github.com/knowsys/vlog4j-example) includes the following lines in its `<dependencies></dependencies>`:

```
<dependency>
      <groupId>${vlog4jGroupId}</groupId>
      <artifactId>vlog4j-core</artifactId>
      <version>${vlog4jVersion}</version>
    </dependency>
    <dependency>
      <groupId>${vlog4jGroupId}</groupId>
      <artifactId>vlog4j-parser</artifactId>
      <version>${vlog4jVersion}</version>
    </dependency>
    <dependency>
      <groupId>${vlog4jGroupId}</groupId>
      <artifactId>vlog4j-owlapi</artifactId>
      <version>${vlog4jVersion}</version>
    </dependency>
    <dependency>
      <groupId>${vlog4jGroupId}</groupId>
      <artifactId>vlog4j-graal</artifactId>
      <version>${vlog4jVersion}</version>
    </dependency>
    <dependency>
      <groupId>${vlog4jGroupId}</groupId>
      <artifactId>vlog4j-rdf</artifactId>
      <version>${vlog4jVersion}</version>
    </dependency>
```

The modules available via Maven include:

* **vlog4j-core**: essential data models for rules and facts, and essential reasoner functionality
* **vlog4j-parser**: support for processing knowledge bases in VLog4j syntax
* **vlog4j-owlapi**: support for converting rules from OWL ontology, loaded with the OWL API
* **vlog4j-graal**: support for converting rules, facts and queries from [Graal](http://graphik-team.github.io/graal/) API objects and [DLGP](http://graphik-team.github.io/graal/doc/dlgp) files
* **vlog4j-rdf**: support for reading from RDF files in Java (not required for loading RDF directly during reasoning)


The released packages use vlog4j-base, which packages system-dependent binaries for Linux, MacOS, and Windows, and should work out of the box with current versions of these systems. In case of problems, or if you are using the current development version, own binaries can be compiled as follows:

* Run [build-vlog-library.sh](https://github.com/knowsys/vlog4j/blob/master/build-vlog-library.sh) or execute the commands in this file manually. This will compile a local jar file on your system, copy it to ```./vlog4j-core/lib/jvlog-local.jar```, and install the new jar locally in Maven in place of the distributed version of vlog4j-base.
* Run ```mvn install``` to test if the setup works

Documentation
-------------
* The module **vlog4j-examples** includes short example programs that demonstrate various features and use cases
* [JavaDoc](https://knowsys.github.io/vlog4j/) is available online and through the Maven packages.
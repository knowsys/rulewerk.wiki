### Features
VLog4j standalone client is a command line tool that executes full materialization of a knowledge base, using just our [rule syntax](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-grammar)

Given a program and one or more queries, VLog4j standalone client can:
* print the query result (or only its size) in the standard output.
* save the query results into a directory.

Required parameters:
* `--rule-file=<ruleFiles>`: a rule program
* `--query=<queryStrings>`: a query, or set of queries specified one by one. ([examples](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-by-examples))

Optional parameters:
* `--chase-algorithm=<chaseAlgorithm>`: Chase algorithm. RESTRICTED_CHASE (default) or SKOLEM_CHASE.
* `--log-file=<logFile>`: Log file of VLog (c++ library). VLog will log to the default system output by default.
* `--log-level=<logLevel>`: Log level of VLog (c++ library). One of: DEBUG, INFO, WARNING (default), ERROR.
* `--output-query-result-directory=<outputQueryResultDirectory>`: Directory to store the model. Used only if `--save-query-results` is true. "query-results" by default.
* `--print-complete-query-result`: Boolean. If true, Vlog4jClient will print the query results in stdout. False by default.
* `--print-query-result-size`: Boolean. If true, Vlog4jClient will print the size of the query result. True by default.
* `--query=<queryStrings>`: Positive not-ground Literals to query after materialization in [RLS syntax](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-grammar)
* `--rule-file=<ruleFiles>`: Rule file(s) in rls syntax
* `--save-query-results`: Boolean. If true, Vlog4jClient will save the query result into `--output-query-result-directory`. False by default
* `--timeout=<timeout>`: Timeout in seconds. Infinite by default




### Compilation

After cloning or downloading the repository it is necessary to install the project with maven, and then install the `client` profile in the vlog4j-client module.
```
$ git clone https://github.com/knowsys/vlog4j.git
$ cd vlog4j
$ mvn install
$ cd vlog4j-client
$ mvn install -Pclient
```
This generates the file `target/standalone-vlog4j-client-0.5.0-SNAPSHOT.jar`

### Prepare the environment
Let's assume that we have a directory called `doid-example` where we store (1) our VLog4j command line tool renamed to `vlog4j.jar`, (2) an RDF file, and a rule file in our [syntax](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-grammar).
```
$ mkdir doid-example
$ cd doid-example
$ wget https://raw.githubusercontent.com/knowsys/vlog4j/master/vlog4j-examples/src/main/data/input/doid.nt.gz
$ wget https://raw.githubusercontent.com/knowsys/vlog4j/master/vlog4j-examples/src/main/data/input/doid.rls
$ cp your-vlog4j-path/vlog4j-client/target/standalone-vlog4j-client-0.5.0-SNAPSHOT.jar ~/doid-example/vlog4j.jar
```
**Please note** that `your-vlog4j-path` needs to be replaced with the correct path

After executing the previous commands, the doid-example folder should looks like:
```
.
├── doid.nt.gz
├── doid.rls
└── vlog4j.jar

0 directories, 3 files
```
### Running VLog4j command line tool

The following code executes the Doid example, but it ends with an error that is solved bellow
```
java -jar vlog4j.jar materialize --rule-file=doid.rls --query=humansWhoDiedOfCancer\(?X\) --query=humansWhoDiedOfNoncancer\(?X\)
Configuration:
  --rule-file: doid.rls
  --query: humansWhoDiedOfCancer(?X)
  --query: humansWhoDiedOfNoncancer(?X)
  --log-file: null
  --log-level: WARNING
  --chase-algorithm: RESTRICTED_CHASE
  --timeout: none
  --print-query-result-size: true
  --print-complete-query-result: false
Executing the chase ...
2019-10-28 22:17:51 INFO  - Started loading knowledge base ...
[0x1a626ee50f25a99a 2019-10-28 22:17:51] ERROR  Could not find doid
Something went wrong. Please check the log file.Could not find doid
```

This error is produced because the line 4 in file doid.rls contains a wrong relative path. To fix this issue, we need to replace the line 
```
@source doidTriple(3): load-rdf("src/main/data/input/doid.nt.gz") .
```
with the line
```
@source doidTriple(3): load-rdf("doid.nt.gz") .
```

After fixing the error, we can lunch the process again and see the results
```
$ java -jar vlog4j.jar materialize --rule-file=doid.rls --query=humansWhoDiedOfCancer\(?X\) --query=humansWhoDiedOfNoncancer\(?X\)
Configuration:
  --rule-file: doid.rls
  --query: humansWhoDiedOfCancer(?X)
  --query: humansWhoDiedOfNoncancer(?X)
  --log-file: null
  --log-level: WARNING
  --chase-algorithm: RESTRICTED_CHASE
  --timeout: none
  --print-query-result-size: true
  --print-complete-query-result: false
Executing the chase ...
2019-10-28 22:23:46 INFO  - Started loading knowledge base ...
2019-10-28 22:23:46 INFO  - Finished loading knowledge base.
2019-10-28 22:23:46 INFO  - Started materialisation of inferences ...
2019-10-28 22:24:40 INFO  - Completed materialisation of inferences.
Answering queries ...
Number of query answers in humansWhoDiedOfCancer(?X): 586
Number of query answers in humansWhoDiedOfNoncancer(?X): 18009
2019-10-28 22:24:40 INFO  - Reasoner closed.
Process completed.
```
Where we can see that according to [Wikidata](https://www.wikidata.org/), 586 humans died of cancer related issues during 2018.

### Getting help
To see all the options available in the command line tool, just execute `java -jar vlog4j.jar materialize`
```
$ java -jar vlog4j.jar materialize
Missing required options [--rule-file=<ruleFiles>, --query=<queryStrings>]
Usage: java -jar VLog4jClient.jar materialize [[--print-query-result-size]
       [--print-complete-query-result]] [[--save-query-results]
       [--output-query-result-directory=<outputQueryResultDirectory>]]
       [--chase-algorithm=<chaseAlgorithm>] [--log-file=<logFile>]
       [--log-level=<logLevel>] [--timeout=<timeout>] --query=<queryStrings>
       [--query=<queryStrings>]... --rule-file=<ruleFiles>
       [--rule-file=<ruleFiles>]...
Execute the chase and store the literal's extensions
      --chase-algorithm=<chaseAlgorithm>
                             Chase algorithm. RESTRICTED_CHASE (default) or
                               SKOLEM_CHASE.
      --log-file=<logFile>   Log file of VLog (c++ library). VLog will log to
                               the default system output by default
      --log-level=<logLevel> Log level of VLog (c++ library). One of: DEBUG,
                               INFO, WARNING (default), ERROR.
      --output-query-result-directory=<outputQueryResultDirectory>
                             Directory to store the model. Used only if
                               --save-query-results is true. "query-results" by
                               default.
      --print-complete-query-result
                             Boolean. If true, Vlog4jClient will print the
                               query result in stdout. False by default.
      --print-query-result-size
                             Boolean. If true, Vlog4jClient will print the size
                               of the query result. True by default.
      --query=<queryStrings> Positive not-ground Literals to query after
                               materialization in rls syntax. Vlog4jClient will
                               print the size of its extension
      --rule-file=<ruleFiles>
                             Rule file(s) in rls syntax
      --save-query-results   Boolean. If true, Vlog4jClient will save the query
                               result into --output-query-result-directory.
                               False by default.
      --timeout=<timeout>    Timeout in seconds. Infinite by default
```
VLog4j standalone client is a command line tool that executes full materialization of a knowledge base, using just our [rule syntax](https://github.com/knowsys/vlog4j/wiki/VLog4j-rule-syntax-grammar).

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

The following code executes the doid example 

We can run `vlogj4.jar` by calling `java -jar vlog4j.jar` and then follow the following instructions.

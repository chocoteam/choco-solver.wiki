The package also embedded a FlatZinc parser and constraint descriptions for MiniZinc.
This page will describe how to prepare your environment and use Galak to solve MiniZinc problems.

**First**, download and install [G12 MiniZinc distribution version 1.5.1](http://www.g12.csse.unimelb.edu.au/minizinc/download.html).

**Then**, you need to compile the sources of Galak using Maven:

`$>mvn clean compile install -DskipTests`

Be sure it produces a JAR file : ./parser/target/parser-rocs-1.0-SNAPSHOT-with-dep.jar

==== NEW ====
**Run** the following command:

`minizinc -v -G galak ./model.mzn -d data.dzn -f "java -cp .:./src/parser/target/parser-rocs-1.0-SNAPSHOT-with-dep.jar -Dlogback.configurationFile=./src/shell/config.xml parser.flatzinc.ParseAndSolve -tl 1000 -f "`

=== OLD ====
**A** Python script is available in ./src/shell/mzn2choco.py to parse and solve minizinc problems:
`python2.6 mzn2choco.py -f model.mzn -d data.dzn`

it also solve flatzinc files:
`python2.6 mzn2choco.py -f model.fzn`

**Otherwise**, one can parse and solve using the following commands.

First parse from MiniZinc to FlatZinc using Galak librairies:

`mzn2fzn --stdlib-dir ./parser/src/lib/minizinc/ -G std model.mzn -d data.dzn`

it produces a .fzn file.

Then, solve the FlatZinc problem using Galak:

`java -cp .:./parser/target/parser-rocs-1.0-SNAPSHOT-with-dep.jar -Dlogback.configurationFile=./src/shell/config.xml parser.flatzinc.ParseAndSolve -f model.fzn`
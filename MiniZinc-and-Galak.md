The package also embedded a FlatZinc parser and constraint descriptions for MiniZinc.
This page will describe how to prepare your environment and use Galak to solve MiniZinc problems.

**First**, download and install [G12 MiniZinc distribution version 1.5.1](http://www.g12.csse.unimelb.edu.au/minizinc/download.html) into `/usr/local/minizinc-1.5.1/`.

**Then**, you need to compile the sources of Galak using Maven:

`$>mvn clean compile install -DskipTests`

Be sure it produces a JAR file : ./parser/target/parser-rocs-1.0-SNAPSHOT-with-dep.jar, then copy it into the fzn directory: 

`$>cp ./parser/target/parser-rocs-1.0-SNAPSHOT-with-dep.jar ./parser/src/fzn/choco.jar`

and make a link to the constraint definitions:

`$>ln -s ./parser/src/lib/minizinc/galak/ /usr/local/minizinc-1.5.1/lib/minizinc/galak`

**Now** you should be ready to solve Minizinc and Flatzinc instances.

PS: a `$>chmod 755 fzn_choco` can be required to run it.

PPS: you can set the $CHOCO_PATH to the correct path to avoid using `-c <dir>` option.

## Flatzinc a minizinc file using galak:
**Run** the following command:

`mzn2fzn -v -G galak ./alpha.mzn`

With data:

`minizinc -v -G galak ./black-hole.mzn ./9.dzn`

## Solve a problem without data 
**Run** the following command:

`minizinc -v -G galak ./alpha.mzn -f /path/to/fzn/fzn_choco --fzn-flags "-c /path/to/fzn/ --time-limit 1000"`

where `/path/to/fzn` is the **absolute** path to the fzn directory in galak distro (`./parser/src/fzn/`); the time limit is in ms.

## Solve a problem with data 
**Run** the following command:

`minizinc -v -G galak ./black-hole.mzn ./9.dzn -f /path/to/fzn/fzn_choco --fzn-flags "-c /path/to/fzn/ --time-limit 9000"`

## Run benchmarks
**One** can solve an entire directory of minizinc models.
Go to `/usr/local/minizinc-1.5.1/benchmarks`:

`./runbenchmarks --mzn2fzn-flags "-G galak" -f /path/to/fzn/fzn_choco --fzn-flags "-c /path/to/fzn/ --time-limit 900000" --check-soln ./black-hole/`

PS: a `$>chmod 755 runbenchmark` can be required to run it.
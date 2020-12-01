# Setup

For this project, you'll need to download this repo [silver](https://github.com/jyoo980/silver), [silicon](https://github.com/viperproject/silicon), and the [Z3 Theorem Prover](https://github.com/Z3Prover/z3). Silver is a historical name for the Viper Intermediate Verification. In most places where the documentation references Silver, you can swap it for Viper and it'll still be equivalent. Silicon can be thought of as the backend for the silver frontend. It is responsible for the transformation of the high-level Viper language to something Z3 can verify.

You can use the script below to (mostly) automate this process

```bash
#!/bin/bash

git clone git@github.com:viperproject/silver.git
printf "\n Successfully cloned Silver! \n"

git clone git@github.com:viperproject/silicon.git
printf "\n Successfully cloned Silicon! \n"

git clone git@github.com:Z3Prover/z3.git
printf "\n Successfully cloned Z3! \n"

printf "\n Setting up Z3...\n"
cd z3/
python scripts/mk_make.py
cd build/
make
printf "\n Successfully installed Z3! \n"

printf "\n Linking Silver and Silicon... \n"
cd ../../
cd silicon && ln -s ../silver silver
printf "\n Compiling Silicon ... \n"
sbt compile 

printf "\n Dependencies installed! \n"
printf "\n Run Silver locally within repo: ./silicon.sh --z3Exe '<path_to_z3_executable>' <path_to_vpr_file> \n"
```

Once you're done installing these dependencies (and any listed below), you're ready to locally develop Viper.

## Dependencies

* [silver/viper](https://github.com/jyoo980/silver)
* [silicon](https://github.com/viperproject/silicon)
* [Z3 Theorem Prover](https://github.com/Z3Prover/z3)
* [sbt](https://www.scala-sbt.org/)
* [Scala 2.12+](https://www.scala-lang.org/)
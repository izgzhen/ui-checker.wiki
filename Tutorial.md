## Get started

Before diving into the code, make sure to walk through https://github.com/izgzhen/ui-checker#getting-started.
You don't have to run it on an arbitrary APK if you don't have one on hand. But you should make sure that
`make test` can pass on your computer.

## Overview

The [UI checker tool](https://github.com/izgzhen/ui-checker/blob/master/main.py) detects whether there
are some GUI-related facts that violate given specification in two steps:

- Run [MarkII static analysis engine](https://github.com/izgzhen/markii) on the APK to extract its GUI-related
facts to a folder (see its README for more about it)
- Run Souffle Datalog solver to find violations

## Codebase

This repo is mainly made of wrapper scripts.  See [markii wiki](https://github.com/izgzhen/markii/wiki for more info about static analysis.
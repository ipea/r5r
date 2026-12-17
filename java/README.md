# Java readme

The `r5` subdirectory here is a git submodule. Do not edit code in it directly. To update the R5 version used by r5r, `cd` into `java/r5`, run `git fetch`, then `git checkout TAG_OR_COMMIT_HASH`, then commit `java/r5`.

The `r5` source code (excluding tests, because those are run upstream) is bundled into the R source package. At package build time, the `r5` dependencies are pulled in via Gradle/Maven and included in the binary package.
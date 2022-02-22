Two parts: YAML script and additional scripts under ./ci/

There are github actions available for many of the below, which should allow to do this already.

[[_TOC_]]

# YAML

three stages:
- activation: licenses for docker, unity
- test: testing suite for editmode and playmode tests
- build: build for the different platforms (HL1, hL2, android in prep, ios in prep)

variables:
- version numbers and name, license keyes, docker image, path

before_script:
- write out watson keys, and license keys

determine-version:
- fetch last tag from git and then append commit number as minor release version
(tag: 1.2 + commits=12 = 1.2.12)

tests:
- how to call unity in docker image and how to parse results
- script for translating unity specific NUnit.xml to JUnit.xml (may not be required anymore on github)
- read coverage
- this basis test is then executed for playmode and editmode

activation:
- currently commented out for the different platforms, manually executed
- fetch a new activation file

build scripts:
- determine version and save job ID (for slack build/release notice)
- HL1: 
 - set platform to UWP and amd64
 - then build with msbuild.exe
- HL2:
 - same just HL2
- Android:
 - still some probs with Gradle version being pulled in
- build check: used for testing if app can be compiled
- expire the files can be set to 1sec (currently 1 day) and gitlab is configured to keep the last job's files

prerelease-notification:
- notify slack about preview development version build

release-notification:
- same just different slack channel

pages:
- build documentation with docfx (retire this - we have moved to wiki)
- docfx: write out in-code documentation
- but: we should keep in code documentation generation, which currently is not here

# further CI scripts

in the folder

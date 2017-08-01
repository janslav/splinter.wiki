# How does it work

The codebase is split into phases and plugins. 
The phases are, obviously, running one after the other at runtime.

## Phase 0: Boot
This is where command line parameters are parsed and IoC is configured (Unity container). Mostly boring.

## Phase 1: Discovery
Here, plugins are discovered (using MEF) and checked for availability (i.e. opencover plugin checks that opencover is installed).
The test binaries are also discovered. If they were specified on the command line, we just check they exist. But if they weren't, we try to discover them automagically in the working directory. This is done by asking the testrunner plugins whether they fit the profile. The plugin can tell for example by checking dependencies (a dll with nunit dependency probably contains tests) or by even going to class/method level looking for attributes. 
It's even valid to have more test runners in play, although that is normally unlikely.
We then use the coverage plugin (opencover) to run a code-coverage pass on the test binary using the discovered test runner. The point is to discover which tests cover which pieces of test-subject code. 
Why do we need this information? Because it would be unfeasible to run all tests on all mutants, for bigger code this would run forever. We only run those that make sense.

## Phase 2: Mutation
This is the fun part. We know what subject methods (methods being tested) are covered (and thus feasible for mutation) and we know what tests cover them.
The actual mutation is done by code we borrowed from NinjaTurtles project. I can't really comment on its quality at this point, that will show in time. It creates one mutation of the subject methods at a time, and puts the modified assembly in a separate temporary (shadow) directory with all the other files that were in the original working directory. In other words we have a copy of the whole environment, with 1 change in 1 method in 1 assembly. We know what tests were originally covering the mutated method, so we run all these tests, one by one, in this shadow directory, using the testrunner plugin, and we record what tests fail and what pass. 
Depending on the size of the tested code and the test suite, this phase can take quite a long time.

## Phase 3: Reporting results
In this phase we report what we found, to the console, to log files, and to a result data file.
In an ideal world, every mutant will be killed by at least 1 test (i.e. at least 1 test will fail for that mutation). But in real world, some will pass unaffected, so those we report as gaps in the test suite.
In an ideal world, every test will have killed at least 1 mutant (i.e. the test will fail at least once during the whole Phase 2). But in the real world, some tests will find nothing, so those we report as useless.
And last but not least, we report the metrics from which devops fans can draw their graphs and piecharts. We say how many mutants we produced and how many of those were killed ( this would be the "real coverage"), and how many tests we ran and how many of that were useless.
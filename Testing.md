To run all the tests, do `script/test`

# Integration Tests

For now, I've set up crude integration testing, which is hooked into CircleCI.

The idea is that, with manual testing, you can enter a form at the REPL and then examine the result. The core of this idea is captured so that you can add forms to a script and also the expected results in an output file.

To add a new integration test, edit `int-test/script/gen-actual` to add some new forms that will produce deterministic output. Then the tests will fail because the actual output is not yet captured in the expected output file (a simple diff is done).

To incorporate the diffs, run `script/certify`. This will copy the stdout and stderr onto the existing files in the REPL to be included with your commit.

# ClojureScript Unit Tests

Plan: Run the ClojureScript unit tests using Planck itself as as the environment.

Need to do:

1. Support for multiple source directories, so we can specify `-s src -s test`
2. Make it so that `cljs.test` is included in the `out` directory (maybe always include it when building?)
3. Add a command to the overall test script to run these tests and fail the tests if something is broken

# Objective-C Unit Tests

Plan: Set up normal Xcode unit tests and hook them into the overall test script.
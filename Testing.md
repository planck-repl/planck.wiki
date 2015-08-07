For now, I've set up crude integration testing, which is hooked into CircleCI.

The idea is that, with manual testing, you can enter a form at the REPL and then examine the result.

This is captured where you can add such forms to a script and also to an output file.

To run all the tests, do `script/test`

To add a new integration test, edit `int-test/script/gen-actual` to add some new forms that will produce deterministic output. Then the tests will fail because the actual output is not yet captured in the expected output file (a simple diff is done).

To incorporate the diffs, run `script/certify`. This will copy the stdout and stderr onto the existing files in the REPL to be included with your commit.
To identify things that need to be done in the Planck C port, below is a high-level list. If you'd like to address an item, feel free to pick one and add your name/id to it (that way we don't have multiple people addressing the same things).

Also, if you discover a feature that is in the Objective-C version of Planck and is not yet on this list, feel free to add to the list.

## TODO

* Support `planck.core/exit`, process exit code
* Port over Socket REPL capability (@mfikes)
* Port over [keymap configuration](https://github.com/mfikes/planck/commit/c8f6eaad8e873ade136bf840d6b4e7b0ac64d256#diff-54b4c23ca8325db620af177c269ec40cR697)
* Add platform-dependent timers implementations to `timers.c`
* Detect pasting and behave like Planck Obj-C

## Done

* Defer shutdown until timeouts complete (@mfikes)
* Port support for `setTimeout` (@mfikes)
* Implement `PLANCK_READ_PASSWORD` (@mfikes)
* Port native theme support (@mfikes)
* Implement `PLANCK_LIST_FILES` (@mfikes)
* Implement `PLANCK_DELETE` (@mfikes)
* Implement `PLANCK_FILE_*_STREAM_*` primitives (@mfikes)
* Implement `PLANCK_FSTAT` (@mfikes)
* Implement `PLANCK_FILE_[READER|WRITER]*` primitives (@mfikes)
* Suppress verbose print output during startup. [Issue](https://github.com/mfikes/planck/issues/316) (@mfikes)
* Port `planck.shell` capability (@johanatan, #332 & #333)
* Port ability to quit with `:cljs/quit`, `exit`, _etc._ (@heyLu, #317)
* Port ability to enter multi-line forms (@heyLu, #317)
* Port the cursor hopping that happens when you hit closing `)`, `]`, _etc._ (@heyLu, #317)
* Start up ClojureScript engine in background thread (@heyLu, #314)
* Support for `planck.http` via libcurl (@heyLu, #311)
* Support for tab completions (@heyLu, #308)
* Track current namespace (@heyLu, #307)
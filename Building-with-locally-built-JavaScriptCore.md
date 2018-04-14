### Notes on how to build Planck against a local build of JavaScriptCore

```
git clone https://github.com/WebKit/webkit
cd webkit
Tools/Scripts/build-webkit --jsc-only --debug
```

```
export DYLD_FRAMEWORK_PATH=/Users/mfikes/Desktop/webkit/WebKitBuild/Debug/lib
```

```
planck
```

```
CMAKE_FRAMEWORK_PATH=/Users/mfikes/Desktop/webkit/WebKitBuild/Debug/lib script/build --fast
```
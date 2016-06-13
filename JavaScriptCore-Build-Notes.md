Notes on building JavaScriptCore

# Linux

> Update: See this instead of the below: https://constellation.github.io/blog/2016/05/02/how-to-build-javascriptcore-on-your-machine/

Set up Ubuntu 14.04.03 server (under Parallels).

Get the code.

```
sudo apt-get install subversion
svn checkout https://svn.webkit.org/repository/webkit/trunk WebKit
```

Follow instructions from here: http://trac.webkit.org/wiki/BuildingGtk

```
Tools/gtk/install-dependencies
```

Install GCC 4.9 (see http://askubuntu.com/a/581497)

```
Tools/Scripts/update-webkitgtk-libs
```

Edit the `OptionsGTK.cmake` file to make it not fail when looking for GCC 4.9.0.

Then build JavaScriptCore.

```
WebKit/Tools/Scripts/build-jsc --gtk
```
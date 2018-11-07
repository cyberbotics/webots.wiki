This page explains how to recompile the OpenCV dependency on every platforms.

### Get package

From `http://opencv.org/downloads.html`
Get `OpenCV-2.4.3.exe` (Windows), `OpenCV-2.4.3.tar.bz2` (Linux)
And move it in `~/software`

### Extract the package

Linux:
```
tar -xjf OpenCV-2.4.3.tar.bz2
```
Windows:
```
OpenCV-2.4.3.exe
```
Then:
```
mv OpenCV-2.4.3 opencv
cd opencv/
```

### Compile

```
mkdir build
cd build/
```

On Windows:
```
With Cmake gui, set the source to opencv/src and the destination to opencv/build, set the generator to "MSYS Makefiles", click on configure twice, then generate
```

Linux:
```
(Be careful to have libgtk2.0-dev and pkg-config installed)
cmake ..
make
```

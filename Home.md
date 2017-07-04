## Install Emscripten

Follow step 2, 3, 4 of
https://github.com/ucisysarch/opencvjs#how-to-build

## Download code

```sh
$ git clone https://github.com/huningxin/opencv.git
```

## Build
```sh
$ cd opencv
$ mkdir build_js
$ cd build_js
$ cmake -D CMAKE_TOOLCHAIN_FILE=${EMSCRIPTEN}/cmake/Modules/Platform/Emscripten.cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
$ make -j7
```
## Test
### In browser
```sh
$ cd bin
$ python serve.py
```

Launch browser to `http://localhost:8000`.

Tests include:
* tests.html
* features_2d.html
* img_proc.html
* face_detect.html

### In Node.js
```sh
$ cd bin
$ npm install
$ node tests.js
```

## Build Documentation
This will create offline version of OpenCV's complete official documentation in HTML.
First, install Doxygen (a documentation generation tool).
```sh
$ apt-get install doxygen
```
Append `-D BUILD_DOCS=True` to the `cmake` command line.
Then, in build_js folder
```sh
$ make doxygen
```
After build succeeds, open `build_js/doc/doxygen/html/index.html` in the browser.

## API list
https://docs.google.com/spreadsheets/d/1uUbKcXBRVDX9oHp6cTCvvSqozqz42BaRcznwxwGFUEM/edit#gid=0
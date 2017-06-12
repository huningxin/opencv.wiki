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
$ cmake -D CMAKE_TOOLCHAIN_FILE=${EMSCRIPTEN}/cmake/Modules/Platform/Emscripten.cmake -D CMAKE_BUILD_TYPE=Debug -D CMAKE_INSTALL_PREFIX=/usr/local ..
$ make -j7
```
## Test
### In browser
```sh
$ cd bin
$ python server.py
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
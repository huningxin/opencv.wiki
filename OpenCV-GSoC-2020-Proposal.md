1. #### _IDEA:_ OpenCV.js: WASM SIMD optimization 2.0
   * ***Description:*** Through GSoC 2019 project [Improve the performance of JavaScript version of OpenCV (OpenCV.js)](https://gist.github.com/Wenzhao-Xiang/8636e239c20e0eda839833f9d363828e), the performance of some kernels, e.g. Threshold, are improved significantly by applying WebAssembly (WASM) SIMD intrinsics and WebWorker/SharedArrayBuffer threads. However as WASM SIMD spec was still under active development in 2019, there were remaining some issues that include low performance for some kernels, e.g. cvtColor and resize, lack of 64bit intrinsics support. And due to limited scope, there were only 3 kernels in the perf tests of OpenCV.js. With WASM SIMD spec will be in stable in 2020, it would be good to improve the WASM SIMD optimization of OpenCV.js by fixing remaining perf issues and target more kernels.
   * ***Expected Outcomes:*** 
      * Implement 64bit intrinsics
      * Improve the performance of cvtColor and resize kernels
      * Refactory the perf test framework for js module for better code reuse
      * Add more perf tests for kernels of imgproc, dnn and objectdetect modules
      * Fix any potential perf issues due to new perf tests
   * ***Resources:***
      * [Improve the performance of JavaScript version of OpenCV.js (GSoC 2019)](https://gist.github.com/Wenzhao-Xiang/8636e239c20e0eda839833f9d363828e)
      * [WebAssembly SIMD](https://www.chromestatus.com/feature/6533147810332672)
      * [JavaScript module](https://github.com/opencv/opencv/tree/master/modules/js)
      * [OpenCV.js tutorials](https://docs.opencv.org/master/d5/d10/tutorial_js_root.html)
    * ***Skills Required:*** C++, JavaScript, HTML, WebAssembly, performance optimization, multi-threading and SIMD. Fluent in written English.
    * ***Mentors:*** Ningxin Hu, Vitaly Tuzov
    * ***Difficulty:*** Medium 
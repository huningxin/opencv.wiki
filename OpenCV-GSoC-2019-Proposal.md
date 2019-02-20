1. ### Area: Programming Language
   1. #### _IDEA:_ Improve the performance of JavaScript version of OpenCV (OpenCV.js)
      * ***Description:*** OpenCV.js makes OpenCV functions available to JavaScript developers by compiling its C++ implementation to WebAssembly (or Asm.js) and exposing them through a JavaScript binding. However the current version of OpenCV.js only runs in single thread and doesn't use SIMD instructions. This causes the performance of OpenCV.js is far below the native version and prevents some real-time use cases to be deployed in web browser. This task aims to improve the performance of OpenCV.js by exploiting parallelism of CPU. This requires to port the parallel implementations of OpenCV source code to web by leveraging Threads and SIMD features of WebAssembly.
      * ***Expected Outcomes:*** 
         * Speedup OpenCV.js by multi-threading
         * Speedup OpenCV.js by SIMD
         * Speedup OpenCV.js by both multi-threading and SIMD
         * Create OpenCV.js benchmark and profile the performance on multiple platforms
         * Create a real-time demo by leveraging parallel version of OpenCV.js
         * Resources
            * [OpenCV.js paper (including earlier experiments for parallelism by Web Worker and SIMD.js](https://dl.acm.org/citation.cfm?id=3204949.3208126)
            * [WebAssembly Threads](https://www.chromestatus.com/feature/5724132452859904)
            * [WebAssembly SIMD](https://www.chromestatus.com/feature/6533147810332672)
            * [JavaScript module](https://github.com/opencv/opencv/tree/master/modules/js)
            * [OpenCV.js tutorials](https://docs.opencv.org/master/d5/d10/tutorial_js_root.html)
      * ***Skills Required:*** C++, JavaScript, HTML, WebAssembly, performance optimization, multi-threading and SIMD. Fluent in written English.
      * ***Mentors:*** Ningxin Hu
      * ***Difficulty:*** Medium 
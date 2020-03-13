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
    * ***Difficulty:*** Medium to Hard
1. #### _IDEA:_ Develop OpenCV.js DNN modules for promising web use cases together with their tutorials
   * ***Description:*** OpenCV.js has dnn module JavaScript API that allows web apps to do deep learning model inference in browser. However, except [a face identification in web browser tutorial](https://docs.opencv.org/master/d5/d86/tutorial_dnn_javascript.html), there are lack of comprehensive tutorials about the deployment of models in different formats, for promising usages like image classification and object detection with interactive web content like HTML5 video and WebRTC video streams.
   * ***Expected Outcomes:*** 
      * Develop comprehensive tutorials about the end-to-end deployment and inference of deep learning models on the Web with OpenCV.js. The model formats include ONNX, TensorFlow, Caffe, Darknet and Pytorch.
      * Develop reusable sample code and helper functions for visual contents on web including image, video (HTML5 video) and camera capture (WebRTC video stream).
      * Develop interactive samples for the deep learning usages including image classification, object detection, segmentation, pose estimation and image processing.
   * ***Resources:***
      * [Person identification tutorial in web browser](https://docs.opencv.org/master/d5/d86/tutorial_dnn_javascript.htm)
      * [JavaScript module](https://github.com/opencv/opencv/tree/master/modules/js)
      * [OpenCV.js tutorials](https://docs.opencv.org/master/d5/d10/tutorial_js_root.html)
      * [Deep Learning in OpenCV](https://github.com/opencv/opencv/wiki/Deep-Learning-in-OpenCV)
      * [Tutorials of DNN module](https://docs.opencv.org/master/d2/d58/tutorial_table_of_content_dnn.html)
    * ***Skills Required:*** C++, JavaScript, HTML, image, canvas, video, WebRTC and experience with deep neural networks.
    * ***Possible Mentors:*** Ningxin Hu
    * ***Difficulty:*** Medium
1. #### _IDEA:_ <Descriptive Title>
   * ***Description:*** 3-7 sentences describing the task
   * ***Expected Outcomes:*** 
      * < Short bullet list describing what is to be accomplished >
      * <i.e. create a new module called "bla bla">
      * < Has method to accomplish X >
      * <...>
   * ***Resources:***
      * [For example a paper citation](https://arxiv.org/pdf/1802.08091.pdf)
      * [For example an existing feature request](https://github.com/opencv/opencv/issues/11013)
      * [Possibly an existing related module](https://github.com/opencv/opencv_contrib/tree/master/modules/optflow) that includes some new optical flow algorithms.
    * ***Skills Required:*** < for example: mastery plus experience coding in C++, college course work in vision that covers optical flow, python. Best if you have also worked with deep neural networks. >
    * ***Possible Mentors:*** < your name goes here >
    * ***Difficulty:*** <Easy, Medium, Hard> 
1. #### _Hardware-accelerated OpenCV.js DNN module through WebNN_
   * ***Description:*** OpenCV.js exposes JavaScript API of dnn module that allows web apps to do deep learning model inference in web browsers. This capability enables web developers to create intelligent usages, like image classification, object detection, segmentation and style transfer, with rich web contents, like images, videos and camera streams. Although OpenCV.js dnn module is using WebAssembly with multi-threading and SIMD128 optimization (the GSoC 2017 project), the OpenCV.js dnn module is still 4-10X slower than the native OpenCV. This is because native OpenCV can leverage more advanced hardware features and even ML-specific accelerators via native instructions and ML APIs, such as AVX2, cuDNN, OpenVINO etc.,. Web Neural Network API (WebNN) is an emerging web standard that allows web apps to access the AI hardware accelerations. WebNN current spec editors are Intel and Microsoft with strong support from Google among others. Our early empirical results indicate that WebNN gets near-native performance on a variety of Intel-based platforms through the open source module oneDNN. We propose to start optimizing OpenCV.js dnn module with WebNN and demonstrate the performance gain.

   * ***Expected Outcomes:*** 
      * Create the WebNN backend prototype for OpenCV.js dnn module in C++
      * Create the WebNN implementation of selected compute intensive operations, like convolution and matrix multiplication in C++
      * Compile the OpenCV.js dnn WebNN backend implementation into WebAssembly
      * Create the performance test of OpenCV.js dnn module, collect and analyze the performance numbers of different implementations including WebAssembly, WebNN and native.

  * ***Resources:***
         * OpenCV js module: https://github.com/opencv/opencv/tree/master/modules/js
         * OpenCV.js dnn tutorials: https://docs.opencv.org/master/d0/db7/tutorial_js_table_of_contents_dnn.html
         * WebNN API spec: https://webmachinelearning.github.io/webnn/  
         * WebNN samples: https://github.com/webmachinelearning/webnn-samples 
         * WebNN native implementation: https://github.com/webmachinelearning/webnn-native 
         * WebNN talk @ W3C WebML workshop: https://www.w3.org/2020/06/machine-learning-workshop/talks/access_purpose_built_ml_hardware_with_web_neural_network_api.html

   * ***Skills Required:*** C++, JavaScript, WebAssembly, Deep Learning
   * ***Possible Mentors:*** Ningxin Hu
   * ***Difficulty:*** Medium to Hard
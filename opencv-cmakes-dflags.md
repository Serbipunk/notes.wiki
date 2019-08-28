# Dependency

* BUILD_CUDA_STUBS  (OFF)
* BUILD_IPP_IW (ON)  [Intel(R) Integrated Performance Primitives (Intel IPP) Integration Wrappers](https://software.intel.com/en-us/ippiw-dev-guide-and-reference-introducing-integration-wrappers-for-intel-integrated-performance-primitives) threading related
* BUILD_ITT (ON) [Intel ITT API](https://software.intel.com/en-us/articles/intel-itt-api-open-source) old profiling library [example](https://github.com/opencv/opencv/issues/9119)
* BUILD_JASPER (OFF) [JasPer is a free implementation of the JPEG-2000 Part-1 standard by Intel](https://software.intel.com/en-us/articles/jasper-installation-bkm)
* BUILD_JPEG (OFF) omit
* BUILD_OPENEXR (OFF) high-dynamic range format [official site](https://www.openexr.com/) [github](https://github.com/openexr/openexr)
* BUILD_PNG (OFF)
* BUILD_PROTOBUF (ON)
* BUILD_TBB (OFF)
* BUILD_TIFF (OFF)
* BUILD_WEBP (OFF) ???


# making language interface

* BUILD_JAVA

# arguments receiver

## BUILD_LIST

[link](https://answers.opencv.org/question/198804/how-to-set-cmake-options-to-compile-some-modules-only/)
there is a BUILD_LIST feature, where you can specify the modules you want , overriding the existing BUILD_opencv_xxxx=ON settings. you'd use it like
`cmake -DBUILD_LIST=dnn,core,calib3d,imgproc,imgcodecs,highgui`


-----

# Building component 

* BUILD_DOCS
* BUILD_EXAMPLES
* BUILD_PERF_TESTS   performance test
* BUILD_SHARED_LIBS
* BUILD_TESTS

--------

# Building preference

* BUILD\_USE\_SYMLINKS (OFF)
* BUILD\_WITH\_DEBUG\_INFO (OFF)

# unknown

BUILD_PACKAGE (ON)
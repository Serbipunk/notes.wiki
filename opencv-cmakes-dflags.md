# Dependency

* BUILD_CUDA_STUBS  (OFF)
* BUILD_IPP_IW (ON)  [Intel(R) Integrated Performance Primitives (Intel IPP) Integration Wrappercores in yours](https://software.intel.com/en-us/ippiw-dev-guide-and-reference-introducing-integration-wrappers-for-intel-integrated-performance-primitives) threading related
*  BUILD\_WITH\_DYNAMIC\_IPP (OFF)  
* BUILD_ITT (ON) [Intel ITT API](https://software.intel.com/en-us/articles/intel-itt-api-open-source) old profiling library [example](https://github.com/opencv/opencv/issues/9119)
* BUILD_JASPER (OFF) [JasPer is a free implementation of the JPEG-2000 Part-1 standard by Intel](https://software.intel.com/en-us/articles/jasper-installation-bkm)
* BUILD_JPEG (OFF) omit
* BUILD_OPENEXR (OFF) high-dynamic range format [official site](https://www.openexr.com/) [github](https://github.com/openexr/openexr)
* BUILD_PNG (OFF)
* BUILD_PROTOBUF (ON)
* BUILD_TBB (OFF)
* BUILD_TIFF (OFF)
* BUILD_WEBP (OFF) ???
* BUILD_ZLIB (OFF) a data-compression library?
MKL_WITH_OPENMP                  OFF                                                                                                           
 MKL_WITH_TBB                     OFF                                                                                                           
 OPENCL_FOUND                     OFF
 WITH_1394                        ON                                                                                                            
 WITH_ARAVIS                      OFF                                                                                                           
 WITH_CLP                         OFF                                                                                                           
 WITH_CUDA                        OFF                                                                                                           
 WITH_EIGEN                       ON                                                                                                            
 WITH_FFMPEG                      ON                                                                                                            
 WITH_GDAL                        OFF                                                                                                           
 WITH_GDCM                        OFF                                                                                                           
 WITH_GIGEAPI                     OFF                                                                                                           
 WITH_GPHOTO2                     OFF                                                                                                           
 WITH_GSTREAMER                   ON                                                                                                            
 WITH_GSTREAMER_0_10              OFF                                                                                                           
 WITH_GTK                         ON                                                                                                            
 WITH_GTK_2_X                     OFF                                                                                                           
 WITH_HALIDE                      OFF                                                                                                           
 WITH_IMGCODEC_HDR                ON                                                                                                            
 WITH_IMGCODEC_PXM                ON                                                                                                            
 WITH_IMGCODEC_SUNRASTER          ON                                                                                                            
 WITH_INF_ENGINE                  OFF                                                                                                           
 WITH_IPP                         ON                                                                                                            
 WITH_ITT                         ON                                                                                                            
 WITH_JASPER                      ON                                                                                                            
 WITH_JPEG                        ON                                                                                                            
 WITH_LAPACK                      ON                                                                                                            
 WITH_LIBV4L                      OFF                                                                                                           
 WITH_MFX                         OFF                                                                                                           
 WITH_OPENCL                      ON                                                                                                            
 WITH_OPENCLAMDBLAS               ON                                                                                                            
 WITH_OPENCLAMDFFT                ON                                                                                                            
 WITH_OPENCL_SVM                  OFF                                                                                                           
 WITH_OPENEXR                     ON                                                                                                            
 WITH_OPENGL                      OFF                                                                                                           
 WITH_OPENMP                      OFF                                                                                                           
 WITH_OPENNI                      OFF                                                                                                           
 WITH_OPENNI2                     OFF                                                                                                           
 WITH_OPENVX                      OFF                                                                                                           
 WITH_PNG                         ON                                                                                                            
 WITH_PROTOBUF                    ON                                                                                                            
 WITH_PTHREADS_PF                 ON                                                                                                            
 WITH_PVAPI                       OFF                                                                                                           
 WITH_QT                          OFF                                                                                                           
 WITH_QUIRC                       ON                                                                                                            
 WITH_TBB                         OFF                                                                                                           
 WITH_TIFF                        ON                                                                                                            
 WITH_UNICAP                      OFF                                                                                                           
 WITH_V4L                         ON                                                                                                            
 WITH_VA                          OFF                                                                                                           
 WITH_VA_INTEL                    OFF                                                                                                           
 WITH_VTK                         ON                                                                                                            
 WITH_WEBP                        ON                                                                                                            
 WITH_XIMEA                       OFF                                                                                                           
 WITH_XINE                        OFF
 opencv_dnn_PERF_CAFFE            OFF                                                                                                           
 opencv_dnn_PERF_CLCAFFE          OFF 

# making language interface

* BUILD_JAVA
------

# arguments receiver

## BUILD_LIST

[link](https://answers.opencv.org/question/198804/how-to-set-cmake-options-to-compile-some-modules-only/)
there is a BUILD_LIST feature, where you can specify the modules you want , overriding the existing BUILD_opencv_xxxx=ON settings. you'd use it like
`cmake -DBUILD_LIST=dnn,core,calib3d,imgproc,imgcodecs,highgui`

-----

# build component

```
 BUILD_opencv_apps                ON                                                                                                            
 BUILD_opencv_calib3d             ON                                                                                                            
 BUILD_opencv_core                ON                                                                                                            
 BUILD_opencv_dnn                 ON                                                                                                            
 BUILD_opencv_features2d          ON                                                                                                            
 BUILD_opencv_flann               ON                                                                                                            
 BUILD_opencv_highgui             ON                                                                                                            
 BUILD_opencv_imgcodecs           ON      
 BUILD_opencv_imgproc             ON                                                                                                            
 BUILD_opencv_java_bindings_gen   ON                                                                                                            
 BUILD_opencv_js                  OFF                                                                                                           
 BUILD_opencv_ml                  ON                                                                                                            
 BUILD_opencv_objdetect           ON                                                                                                            
 BUILD_opencv_photo               ON                                                                                                            
 BUILD_opencv_python_bindings_g   ON                                                                                                            
 BUILD_opencv_python_tests        ON                                                                                                            
 BUILD_opencv_shape               ON                                                                                                            
 BUILD_opencv_stitching           ON                                                                                                            
 BUILD_opencv_superres            ON                                                                                                            
 BUILD_opencv_ts                  ON                                                                                                            
 BUILD_opencv_video               ON                                                                                                            
 BUILD_opencv_videoio             ON                                                                                                            
 BUILD_opencv_videostab           ON                                                                                                            
 BUILD_opencv_world               OFF

 OPENCV_DNN_OPENCL                OFF
```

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
* CV_DISABLE_OPTIMIZATION          OFF                                                                                                           
* CV_ENABLE_INTRINSICS             ON                                                                                                            
* CV_TRACE                         ON      ??
 ENABLE_BUILD_HARDENING           OFF                                                                                                           
 ENABLE_CCACHE                    ON                                                                                                            
 ENABLE_CONFIG_VERIFICATION       OFF                                                                                                           
 ENABLE_COVERAGE                  OFF
 ENABLE_CXX11                     OFF                                                                                                           
 ENABLE_FAST_MATH                 OFF                                                                                                           
 ENABLE_FLAKE8                    OFF                                                                                                           
 ENABLE_GNU_STL_DEBUG             OFF                                                                                                           
ENABLE_IMPL_COLLECTION           OFF                                                                                                           
 ENABLE_INSTRUMENTATION           OFF                                                                                                           
 ENABLE_LTO                       OFF                                                                                                           
 ENABLE_NOISY_WARNINGS            OFF                                                                                                           
 ENABLE_OMIT_FRAME_POINTER        ON                                                                                                            
 ENABLE_PIC                       ON                                                                                                            
 ENABLE_PRECOMPILED_HEADERS       ON                                                                                                            
 ENABLE_PROFILING                 OFF                                                                                                           
 ENABLE_PYLINT                    OFF                                                                                                           
 ENABLE_SOLUTION_FOLDERS          OFF                                                                                                           
 EXECUTABLE_OUTPUT_PATH           /home/bai/lib/opencv-3.4.7/build/bin
 GENERATE_ABI_DESCRIPTOR          OFF                                                                                                           
 INSTALL_CREATE_DISTRIB           OFF                                                                                                           
 INSTALL_C_EXAMPLES               OFF                                                                                                           
 INSTALL_PYTHON_EXAMPLES          OFF                                                                                                           
 INSTALL_TESTS                    OFF                                                                                                           
 INSTALL_TO_MANGLED_PATHS         OFF                                                                                                           
 OPENCV_DUMP_HOOKS_FLOW           OFF                                                                                                           
 OPENCV_ENABLE_MEMORY_SANITIZER   OFF                                                                                                           
 OPENCV_ENABLE_NONFREE            OFF                                                                                                           
 OPENCV_EXTRA_MODULES_PATH              
  OPENCV_FORCE_3RDPARTY_BUILD      OFF                                                                                                           
 OPENCV_GENERATE_PKGCONFIG        ON                                                                                                            
 OPENCV_GENERATE_SETUPVARS        ON                                                                                                        

# unknown

BUILD_PACKAGE (ON)
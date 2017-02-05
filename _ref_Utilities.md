# Utilitiess

## [MatrixUtil]
The abstract definition of the MatrixUtil class, allowing concrete implementations for different platforms (i.e. CUDA, Metal)

#### [CUDAMatrixUtil]
The [CUBLAS] and [CUSOLVER] implementation of the MatrixUtil.

## [ImageUtil]
The abstract definition of the ImageUtil class, allowing concrete implementations for different platforms (i.e. CUDA, Metal). ImageUtil depends on MatrixUtil's Matrix initializers for the low level representations of images.

#### [CUDAImageUtil]
The CUDA implementation of the ImageUtil.

CUDAImageUtil uses the [Nvidia Performance Primitives] library to perform common arithmetic, geometric and statistical operations on  Images that are not already supported by the underlying MatrixUtil.

## [IOUtil]
The I/O Utility handles file management e.g. loading images.

Currently suppported image formats: JPEG, PNG, BMP, ICO.

## [DrawUtil]
The Draw Utility uses [GTK+] v2 to display images and draw elements like keypoints on top of them.

[MatrixUtil]:https://github.com/tylerpayne/computervision/blob/master/utils/MatrixUtil.h
[CUDAMatrixUtil]:https://github.com/tylerpayne/computervision/blob/master/utils/CUDAMatrixUtil.cu
[ImageUtil]:https://github.com/tylerpayne/computervision/blob/master/utils/ImageUtil.h
[CUDAImageUtil]:https://github.com/tylerpayne/computervision/blob/master/utils/CUDAImageUtil.h
[IOUtil]:https://github.com/tylerpayne/computervision/blob/master/utils/IOUtil.h
[DrawUtil]:https://github.com/tylerpayne/computervision/blob/master/utils/DrawUtil.h
[GTK+]:http://www.gtk.org

[CUBLAS]:http://docs.nvidia.com/cuda/cublas/index.html#axzz4UOt5b3uc
[CUSOLVER]:http://docs.nvidia.com/cuda/cusolver/index.html#axzz4UOt5b3uc
[Nvidia Performance Primitives]:http://docs.nvidia.com/cuda/npp/index.html#abstract

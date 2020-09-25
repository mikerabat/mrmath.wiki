The library contains of set of assembler hand optimized low level matrix functions for both x86 and x64 platforms.
Beside the low level matrix functions there are also numerous high level ones like LU decomposition, singular value decomposition, matrix inversion, pseudo inversion and many more.
All functions are written in plain Delphi/assembler and do not need any third party components/dlls!

You can for sure also make a donation to the project if you think it is usefull and want to support the developer.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZSLHV2Z36C9K6)

You can also donate using Bitcoins to the following address:

39oC5eig6PcF95P8yYxJkPo4uFVumuZM56

![Bitcoin address](http://www.mrsoft.org/home/bcaddr.svg)


# Introduction #

The _mrmath_ library contains a set of functions for matrix manipulation. It contains a hughe set for standard matrix handling - like adding or multiplying two matrices as well as function to apply a transformation function on each matrix element. In addition the library contains quite a set of standard linear algebra functions like the QR decomposition or Singular Value Decomposition.

An aim of this library was to provide highly optimized assembler versions in both x86 and x64 code for at least the lower level functions. To access the optimized functionality one needs at least a SSE3 capable processer - anyway the library decides on startup if the processor offers the expected features and if not it switches back to the pure Pascal implementation. In addition the library supports the CPU instruction sets AVX1 and FMA3.

The library itself is split into four parts: the first one consists of a set of pure Pascal procedural functions, a set of procedural highly optimized assembler functions in x86 and x64 versions and a matrix class tying the procedural functions together for easy matrix manipulation. In addition the single threaded matrix is extended by a threaded version, a platform dependent threadpool and a set of threaded matrix procedures. 

# [Installation description click here](Installation) #

# Memory layout #

A matrix is basically interpreted and also stored as an array of double values. The interpretation is row wise e.g. a 4x4 matrix is stored in an array of 16 double values whereas the first row consists of the first 4 values in the array, the second row of the next 4 values etc. All memory allocations are aligned to 32Bytes to avoid any memory access overhead
to SSE and AVX.

To be more flexible in the calculations and to exihibit the advantages of proper memory alignment all of the functions provide some kind of _LineWidth_ parameter for the input and output matrices. This also allows you to easily address sub matrices without doing any memory reallocation.

# Matrix class #

The matrix class provides an interface for base matrix manipulation and matrix memory management. It is basically a wrapper around the standard procedural functions and cares about the nasty details regarding memory management, data access and data initialization.

  * [Construction of objects and assigning data - memory management](MatrixConstructors)
  * [Loading and storing data from and to a stream/file](Persistence)
  * [Manipulating data](ElementManipulation)
  * [Simple matrix manipulation functions](SimpleMatrixFct)
  * [Higher matrix manipulation functions](HigherMatrixFct)
  * [Linear algebra](LinAlg)
  * Eigenvalue calculation

# Additional classes #

There are some mathematical methods that are encapsulated into separate classes:

  * [Principal component analysis and Incremental PCA](PCA)
  * [Kernel Principal component analysis](KPCA)
  * [Independent component analysis](ICA)
  * [Canonical Correlation Analysis](CCA)
  * [Non-Negative Matrix factorization](NNF)
  * [Partial Least Squares](PLS)
  * [Non linear fit](NLF)
  * [Expectation Maximization](EM)
  * [Dynamic Time Warp](DYNWARP)
  * [Robust B Splines](RSPLINES)
  * [Random number generation](RAND)
  * [Statistic functions](STATISTICS)
  * [Correlation](CORR)
  * [Distance calculations](DISTANCE)
  * [t-Distributed Stochastic Neighbor Embedding](TSNE)
  * [Singular Spectrum Analysis](SSA)

# Lessons learned #

During development there have been a few things that I stumbled over:

   * [AVX and FMA are not native to Delphi](AVXASM)
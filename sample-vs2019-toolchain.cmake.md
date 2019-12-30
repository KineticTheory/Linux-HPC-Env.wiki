```cmake
# VS2019 toolchain

set(VENDOR_DIR c:/work/vendors64 CACHE PATH "Location of TPL installations")
set(RANDOM123_INC_DIR c:/work/vendors64/Random123-1.08/include CACHE PATH "Location of Random123 header files")
list(APPEND CMAKE_PREFIX_PATH
  c:/work/vendors64/gsl-2.5
  c:/work/vendors64/lapack-3.8.0
  c:/work/vendors64/metis-5.1.0
  c:/work/vendors64/eospac6 )
```
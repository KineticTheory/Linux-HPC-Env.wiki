# Providing Third Party Libraries

* Draco uses several TPLs.  A couple are required and several are optional:

## Required TPLs

### Random123

* This is a header only TPL.  
* Download location: http://www.deshawresearch.com/downloads/download_random123.cgi/
* These files should be expanded into a directory named `Random123-v.v` under `c:\work\vendors64`

### Gnu Scientific Library

## Optional TPLs

### LAPACK and BLAS

### Metis

### ParMetis

* Download from 

## Vendor environment setup file:

* I usually create a batch file named `setupvendors.bat` for each vendor directory (32-bit and 64-bit).  
* This setup file should have contents similar to this example:

```
VENDOR_DIR=i:\work\vendors
CMAKE_PREFIX_PATH=c:\work\vendors64\gsl-2.4;c:\work\vendors64\Random123-1.09;c:\work\vendors64\lapack-3.8.0
```
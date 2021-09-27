## Purpose
We need an easy way for a user to install a C-API version of parquet (and in the future arrow) for use with Arkouda.

## What we looked at
* We looked at `pyarrow` but it wraps the C++ API which we can't link our Chapel based code against.
* A C-API wrapper for Arrow/Parquet/etc. exists here: https://github.com/apache/arrow/tree/master/c_glib which can be manually compiled or installed through your system's package manager if you have super user privileges.  Ideally we're looking for an easy way for a user to get this library installed via `pip`
* fastparquet - This can be installed via `conda` or `pip` and it uses Cython to access Parquet files.  Theoretically this is an underlying C-api itself and we _should_ be able to call the python funcs from C code (and in theory from Chapel), but I'm not overly familiar with how that works.  The Cython tutorial has an example and some documentation here: https://cython.readthedocs.io/en/latest/src/tutorial/embedding.html  I don't think you can call any old python function, only those specifically made compatible via cython compilation ... although this is out of my wheel-house so that could be inaccurate.

## Binary Python Extension Strategy
Just like python packages like `h5py` and `pyarrow` include compiled binaries and headers in theory we should be able to create our own python wrapper/extension package to include the arrow-glib and parquet-glib C-API which can be installed with pip.  This wiki page is going to document that option.

### manylinux
* https://github.com/pypa/manylinux
* https://github.com/pypa/python-manylinux-demo

Manylinux is a project which facilitates the building and distribution of "binary Python extensions as wheels on Linux".  (My understanding is that it provides a docker image to aid in the building portion of the binary extension which can be used on a variety of linux distributions.)  If we are going to try and re-package the `arrow` C-API this looks like a tool which may help us do it.

* h5py also uses manylinux to build their binary extensions
  * https://github.com/h5py/hdf5-manylinux
  * https://github.com/h5py/hdf5-manylinux/blob/master/.github/workflows/build-image.yml

### Sketching out a path
1. Rebuild the arrow/parquet-glib C wrapper library from here https://github.com/apache/arrow/tree/master/c_glib making paths relative so a user can install them locally?  Or is this something the pip install can do, making things _re-locateable_?
2. Create the binary python package which can be either manually installed or uploaded to pip
3. Ideally we could house this as a side project in the Bears-R-Us org
4. We should be able to look at how the `pyzmq` and `h5py` projects do this.
5. At some point we will need to figure out how the Chapel team will want to integrate this ... and whether it makes sense.


## Misc Notes
* Tutorial on python packaging for binary extensions
  * https://python-packaging-tutorial.readthedocs.io/en/latest/binaries_dependencies.html
* Official Apache Arrow install page has all of the various pre-built packages for various systems
  * https://arrow.apache.org/install/
* Pyarrow docs mention it is possible to call via Cython, maybe this is another packaging strategy?
  * https://arrow.apache.org/docs/python/extending.html#
* https://thomastrapp.com/blog/building-a-pypi-package-for-a-modern-cpp-project/
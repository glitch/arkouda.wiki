Investigating how to build Apache Arrow with Parquet support for use with Chapel

***

Chapel will likely need the `C`/glibc wrapper to call the external procedures.

### Building
See [arrow/cpp build instructions](https://github.com/apache/arrow/blob/c420ce284ceb5ee3c807b1a7159bb11d4bc88b3a/docs/source/developers/cpp/building.rst)
Build command for building `arrow/cpp`

```bash
# In arrow/cpp directory
git checkout apache-arrow-0.17.1 
mkdir release
cd release
cmake -DARROW_CSV=ON -DARROW_DATASET=ON -DARROW_FILESYSTEM=ON -DARROW_JSON=ON -DARROW_PARQUET=ON -DARROW_BUILD_EXAMPLES=ON -DARROW_BUILD_UTILITIES=ON -DARROW_BUILD_TESTS=ON ..
```
`Fails`
I trimmed the args down to just cmake which works, but adding parquet support back in looks like it needs openssl-dev which I didn't have installed.

`Solution!` This required deactivating conda `conda deactivate` because it was running into the openssl items installed in conda versus the local OS.

Now run `make` in the same directory (release)

```
cmake -DARROW_CSV=ON -DARROW_DATASET=ON -DARROW_FILESYSTEM=ON -DARROW_JSON=ON -DARROW_PARQUET=ON -DARROW_BUILD_EXAMPLES=ON -DARROW_BUILD_UTILITIES=ON -DARROW_BUILD_STATIC=ON PARQUET_BUILD_EXECUTABLES=ON -DCMAKE_INSTALL_PREFIX:PATH=$HOME/local..
# alt with more stuff enabled
cmake -DARROW_CSV=ON -DARROW_DATASET=ON -DARROW_FILESYSTEM=ON -DARROW_JSON=ON -DARROW_PARQUET=ON -DARROW_PLASMA=ON -DARROW_WITH_ZLIB=ON -DARROW_BUILD_EXAMPLES=ON -DARROW_BUILD_UTILITIES=ON -DARROW_BUILD_STATIC=ON PARQUET_BUILD_EXECUTABLES=ON -DCMAKE_INSTALL_PREFIX:PATH=$HOME/local ..

# Make has separate targets for things, use -j# to speed up the build
# make arrow -j4
# make parquet -j4
# Make everything you configured
make -j4
```

This should build a "release" under the `release` folder.  For me this looks like `.../arrow/cpp/release/release/`.

### Install
```
# When it's done you should be able to install it in your $PREFIX location
make install

# Note: if you build with -DARROW_BUILD_STATIC=ON you should have a file 
# libarrow_bundled_dependencies.a which contains the deps; like an `uber-jar` in java
```
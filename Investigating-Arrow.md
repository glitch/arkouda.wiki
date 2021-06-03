Investigating how to build Apache Arrow with Parquet support for use with Chapel

***

Chapel will likely need the `C`/glibc wrapper to call the external procedures.

### Building
Build command for building `arrow/cpp`
```bash
# In arrow/cpp directory
mkdir release
cd release
cmake -DARROW_CSV=ON -DARROW_DATASET=ON -DARROW_FILESYSTEM=ON -DARROW_JSON=ON -DARROW_PARQUET=ON -DARROW_BUILD_EXAMPLES=ON -DARROW_BUILD_UTILITIES=ON -DARROW_BUILD_TESTS=ON ..
```
`Fails`
I trimmed the args down to just cmake which works, but adding parquet support back in looks like it needs openssl-dev which I didn't have installed.

`Solution!` This required deactivating conda `conda deactivate` because it was running into the openssl items installed in conda versus the local OS.
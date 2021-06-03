Investigating how to build Apache Arrow with Parquet support for use with Chapel

***

Chapel will likely need the `C`/glibc wrapper to call the external procedures.

# Install libs
(Recommended approach)
User your system's package manager to install the appropriate libraries.
```
sudo apt update
sudo apt install -y -V ca-certificates lsb-release wget
wget https://apache.jfrog.io/artifactory/arrow/$(lsb_release --id --short | tr 'A-Z' 'a-z')/apache-arrow-apt-source-latest-$(lsb_release --codename --short).deb
sudo apt install -y -V ./apache-arrow-apt-source-latest-$(lsb_release --codename --short).deb
sudo apt update
sudo apt install libarrow-dev
sudo apt install libarrow-glib-dev
sudo apt install libarrow-dataset-dev libarrow-flight-dev
sudo apt install libparquet-dev libparquet-glib-dev
sudo apt install libplasma-dev libplasma-glib-dev
```

Things should be installed in
`/usr/include`
`/usr/lib` & `/usr/lib/x86_64-linux-gnu/` etc.

## Sample Chapel program
```
// Trying to link in Apache arrow libs.
require "/usr/include/arrow-glib/version.h";
extern const GARROW_VERSION_MAJOR: int(32);
writeln("Arrow major version:", GARROW_VERSION_MAJOR);
```

I saved this as `arrow.chpl`, now lets compile it, this worked for me:
```
chpl arrow.chpl -I/usr/lib/x86_64-linux-gnu/glib-2.0/include/ -I/usr/include/glib-2.0/
./arrow -nl 1
```

It's probably a good idea in the future to make our own `fake.h` header file and pull in the relative-path includes that way.
i.e.
```c
#include "arrow-glib/version.h"
```
In `fake.h`, then in the chapel program replace `require "/usr/include/arrow-glib/version.h"` with `require "fake.h"` and on the command line compilation step you can use `-I/usr/lib/x86_64-linux-gnu/glib-2.0/include/ -I/usr/include/glib-2.0/ -I/usr/include/arrow-glib/` args to specify the paths to find includes.

We'll probably need to do something similar for the actual shared library files using `-L`, `-l`, and `-ldflags` ... disclaimer, I don't fully understand how all of those parts work together.

 
### Places you'll care about
* /usr/lib/x86_64-linux-gnu/glib-2.0/include
* /usr/include/glib-2.0/
* /usr/include/arrow-glib/
* /usr/include/parquet-glib
* /usr/include/plasma-glib
* /usr/lib/x86_64-linux-gnu  __this contains the libraries for arrow, parquet, glib versions, etc.__

## Another Example
Create and print Arrow array from Chapel
```
// Trying to link in Apache arrow libs.

// Compile it:
// chpl arrow.chpl -I/usr/lib/x86_64-linux-gnu/glib-2.0/include/ -I/usr/include/glib-2.0/ -I/usr/include/arrow-glib/ -L/usr/lib/x86_64-linux-gnu/ -larrow-glib

/** fake.h contents to separate the #include headers
  #include "stdlib.h"
  #include "arrow-glib/version.h"
  #include "arrow-glib/arrow-glib.h"
  #include "parquet-glib/arrow-file-reader.h"
*/
// require "fake.h";  // Use this if you want the require headers managed separately.
require "stdlib.h";
require "arrow-glib/version.h";
require "arrow-glib/arrow-glib.h";
require "parquet-glib/arrow-file-reader.h";

private use CPtr;
private use SysCTypes;

extern const GARROW_VERSION_MAJOR: int(32);

writeln("Arrow major version:", GARROW_VERSION_MAJOR);


private extern proc garrow_int32_array_builder_new(): c_void_ptr;
private extern proc garrow_int32_array_builder_append_value(b: c_void_ptr, val:c_int, gerr: c_void_ptr):bool;
private extern proc garrow_array_builder_finish(b: c_void_ptr, gerr: c_void_ptr): c_void_ptr;
private extern proc garrow_array_get_length(a: c_void_ptr): int;
private extern proc garrow_int32_array_get_value(a: c_void_ptr, idx:c_long):int;

var foo:c_void_ptr;
var builder = garrow_int32_array_builder_new();
var success = garrow_int32_array_builder_append_value(builder, 10, foo);
success = garrow_int32_array_builder_append_value(builder, 20, foo);
success = garrow_int32_array_builder_append_value(builder, 30, foo);
writeln("success?", success);

var a = garrow_array_builder_finish(builder, foo);
var a_size = garrow_array_get_length(a);
writeln("arrow array size, a_size:", a_size);
var val=0;
var idx:int(64);
writeln("Read back Arrow array and print values.");
for idx in 0..a_size-1 {
    val = garrow_int32_array_get_value(a, idx);
    writeln("idx:", idx, " val:", val);
}
```
Compile it & run it
```
chpl arrow.chpl -I/usr/lib/x86_64-linux-gnu/glib-2.0/include/ -I/usr/include/glib-2.0/ -I/usr/include/arrow-glib/ -L/usr/lib/x86_64-linux-gnu/ -larrow-glib
./arrow

# Output
Arrow major version:4
success?true
arrow array size, a_size:3
Read back Arrow array and print values.
idx:0 val:10
idx:1 val:20
idx:2 val:30
```

# Compiling from Source :: Not Working Yet
### Building
See [arrow/cpp build instructions](https://github.com/apache/arrow/blob/c420ce284ceb5ee3c807b1a7159bb11d4bc88b3a/docs/source/developers/cpp/building.rst)
Build command for building `arrow/cpp`

```bash
# WARNING: If conda is activate it will mess up the library paths
conda deactivate

# In arrow/cpp directory
git checkout apache-arrow-0.17.1 
mkdir release
cd release
cmake -DARROW_CSV=ON -DARROW_DATASET=ON -DARROW_FILESYSTEM=ON -DARROW_JSON=ON -DARROW_PARQUET=ON -DARROW_PLASMA=ON -DARROW_WITH_ZLIB=ON -DARROW_BUILD_EXAMPLES=ON -DARROW_BUILD_UTILITIES=ON -DARROW_BUILD_STATIC=ON PARQUET_BUILD_EXECUTABLES=ON -DCMAKE_INSTALL_PREFIX:PATH=$HOME/local ..
```

Now run `make` in the same directory (release)

```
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

## Arrow c_glib for C api
```
# We installed arrow-cpp in an alternate location update library path
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/local/lib

# In root arrow source directory
meson setup c_glib.build c_glib/ --buildtype=release --prefix=$HOME/local

meson compile -C c_glib.build
```
Notes on trying to integrate Apache Arrow via PyArrow into Arkouda (server via Chapel)

Chapel has the ability to call external C functions which is how it uses ZMQ and HDF5.  Arkouda takes advantage of the python installation of these packages (pip/conda installation).  So the question is can we do the same thing for Apache Arrow via `pyarrow` since it can also be installed via pip/conda.

I installed `pyarrow` via conda into a conda environment which I named arrow:  `~/local/miniconda/envs/arrow/`

The header files and libraries are located in
- `~/local/miniconda/envs/arrow/include/arrow`
- `~/local/miniconda/envs/arrow/include/arrow/python`
- `~/local/miniconda/envs/arrow/lib`

I created the following Chapel file to try and import a `pyarrow` function call `import_pyarrow`
```
writeln("Test to see if I can import arrow");

require "arrow/python/pyarrow.h", "arrow/python/api.h";
extern proc import_pyarrow(): int;

var x = import_pyarrow();
writeln("import_pyarrow:", x);
```

I compiled via:
```
chpl arrow.chpl -I$HOME/local/miniconda3/envs/arrow/include -L$HOME/local/miniconda3/envs/arrow/lib/ --ldflags="-Wl,$HOME/local/miniconda3/envs/arrow/lib"
```

This fails with the message:
```
<snip>...include/arrow/python/platform.h:24:10: fatal error: iostream: No such file or directory
 #include <iostream>
          ^~~~~~~~~~
compilation terminated.
```

`iostream` is not a standard C library, it's a C++ lib and since the pyarrow/Arrow implementation we're trying to call is a C++ one it can't find those... which is likely because Chapel is only really supporting C external calls (caveat, I'm still new at this, you could _probably_ get it to work by changing up the underlying compiler or plumbing in the C++ libs, etc.)

That said, there is a C wrapper for pyarrow which is best installed through your favorite package manager.  See Arrow's install notes for your platform:
- https://arrow.apache.org/install/

Currently if we want to try to include Arrow support in Arkouda, I think going the route of the C wrapper is probably best.
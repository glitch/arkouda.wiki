
Sample compilation line for linking in HDF5 libs
```
chpl -lhdf5 -lhdf5_hl -I${HOME}/miniconda3/envs/ak-base/include -L${HOME}/miniconda3/envs/ak-base/lib --ldflags="-Wl,-rpath,${HOME}/miniconda3/envs/ak-base/lib" hdf5-fun.chpl
```
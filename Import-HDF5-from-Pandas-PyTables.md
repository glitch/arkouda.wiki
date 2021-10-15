## Issue #953
https://github.com/Bears-R-Us/arkouda/issues/953

## Creating the file

## Issues with Chapel HDF5 Table API

### Sample compilation line for linking in HDF5 libs
```
chpl -lhdf5 -lhdf5_hl -I${HOME}/miniconda3/envs/ak-base/include -L${HOME}/miniconda3/envs/ak-base/lib --ldflags="-Wl,-rpath,${HOME}/miniconda3/envs/ak-base/lib" hdf5-fun.chpl
```

## Sample code for reading
```chapel
use HDF5;
use CPtr;
use SysCTypes;

// Required HDF5 changes: modules/packages/HDF5.chpl
// Line 1992, `H5TBget_field_info`
// extern proc H5TBget_field_info(loc_id : hid_t, dset_name : c_string, field_names : c_ptr(c_ptr(c_char)), field_sizes : c_ptr(size_t), field_offsets : c_ptr(size_t), ref type_size : size_t) : herr_t;
extern proc H5TBget_field_info(loc_id : C_HDF5.hid_t,
                               dset_name : c_string,
                               field_names : c_ptr(c_ptr(c_char)),
                               field_sizes : c_ptr(size_t),
                               field_offsets : c_ptr(size_t),
                               ref type_size : size_t) : C_HDF5.herr_t;

// HDF5 file made from first 10 lines in CSV file, line 1 header, 9 records
// Converted & loaded to pandas dataframe via ArkoudaNotebook:
//   https://github.com/Bears-R-Us/ArkoudaNotebooks/blob/master/NYCTaxi.ipynb
// Written out via Pandas+PyTables `to_hdf` function:
//   df.to_hdf("yellow_tripdata_2020-01-head10.h5", key="data", mode="w")
var fn = "yellow_tripdata_2020-01-head10.h5";
var file_id = C_HDF5.H5Fopen(fn.c_str(), C_HDF5.H5F_ACC_RDONLY, C_HDF5.H5P_DEFAULT);

// Read the table info with the H5TB API, number of fields & records
var nfields:C_HDF5.hsize_t;
var nrecords:C_HDF5.hsize_t;
C_HDF5.H5TBget_table_info(file_id, "/data/table".c_str(), nfields, nrecords);
writeln("nfields:", nfields, ", nrecords:", nrecords);

// Read the fields info with H5TB API, field names, sizes, offsets
var field_sizes: [0..nfields-1] C_HDF5.hsize_t;
var field_offsets: [0..nfields-1] C_HDF5.hsize_t;
var type_size:C_HDF5.hsize_t;

// Allocate space for array of strings
var c_field_names = c_malloc(c_ptr(c_char), nfields);
for i in 0..<nfields {
    c_field_names[i] = c_calloc(c_char, 255);
}

// C_HDF5.H5TBget_field_info(file_id, "/data/table".c_str(), c_field_names, field_sizes, field_offsets, type_size);
H5TBget_field_info(file_id, "/data/table".c_str(), c_field_names, c_ptrTo(field_sizes), c_ptrTo(field_offsets), type_size);

writeln("type_size:", type_size);
writeln("field_sizes:", field_sizes);
writeln("field_offsets:", field_offsets);

for i in 0..<nfields {
    var field_name = createStringWithNewBuffer(c_field_names[i], 255, 255+1);
    writeln("field_name:", field_name);
}

C_HDF5.H5Fclose(file_id);
```
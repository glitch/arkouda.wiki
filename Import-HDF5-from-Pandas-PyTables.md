## Issue #953
https://github.com/Bears-R-Us/arkouda/issues/953

## Creating the file
The HDF5 file was created using the Arkouda Notebook https://github.com/Bears-R-Us/ArkoudaNotebooks/blob/master/NYCTaxi.ipynb
1. Download https://s3.amazonaws.com/nyc-tlc/trip+data/yellow_tripdata_2020-01.csv
2. `head yellow_tripdata_2020-01.csv > yellow_tripdata_2020-01-head10.csv`
3. Modify the Notebook to read the appropriate file and add
  - `df.to_hdf("yellow_tripdata_2020-01-head10.h5", key="data", format="table", mode="w")`
  - requires PyTable
4. Run the Notebook to generate the file
5. `h5ls -drv yellow_tripdata_2020-01-head10.h5/data/table` Should print out the relevant portions

## Issues with Chapel HDF5 Table API
It was necessary to modify the Chapel HDF5 module's `H5TBget_field_info` (line 1992) signature because you can't write into a `c_string` since it is a constant (field_names).  Also the `field_sizes` and `field_offsets` are arrays not single numeric values.  The following code sample shows the modified function signature for the extern C function.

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
//   df.to_hdf("yellow_tripdata_2020-01-head10.h5", key="data", format="table", mode="w")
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

### Program Output
```
nfields:5, nrecords:9
type_size:152
field_sizes:8 64 56 16 1
field_offsets:0 8 72 128 144
field_name:index
field_name:values_block_0
field_name:values_block_1
field_name:values_block_2
field_name:values_block_3
```

### h5ls output
Relevant section of the h5ls command `h5ls -drv yellow_tripdata_2020-01-head10.csv/data/table`
```
    Type:      struct {
                   "index"            +0    native long
                   "values_block_0"   +8    [8] native double
                   "values_block_1"   +72   [7] native long
                   "values_block_2"   +128  [2] native long
                   "values_block_3"   +144  [1] native 8-bit field
               } 145 bytes
```

The contents of the `values_block_0_kind` (and all `values_block_#_kind` is actually a Python Pickled List object... which is non-portable, however I think it is still relatively parse-able:
```
    Attribute: values_block_0_kind scalar
        Type:      153-byte null-terminated ASCII string
        Data:  "(lp0\nVtrip_distance\np1\naVfare_amount\np2\naVextra\np3\naVmta_tax\np4\naVtip_amount\np5\naVimprovement_surcharge\np6\naVtotal_amount\np7\naVcongestion_surcharge\np8\na."
```
It looks like the opening is `(lp0\nV` followed by the column name, then `\np#\naV` where the number is the index position in the list.  The list part is `\np#\na.` which (I believe) signals the end of the list.


Making some progress on parsing PyTable struct without knowing it apriori
```chapel
use HDF5;
use CPtr;
use SysCTypes;
use List;

// Make a record to hold info about each member component
record PyTableMember {
    var memberIndex:uint(32);
    var memberName:string;
    var memberOffset:uint(64);
    var memberClassType:int;
    var memberArrayClass:int = -1;
    var memberArrayLength:uint(64) = 0:uint(64);
}

var filename = "yellow_tripdata_2020-01-head10.h5";
var fid = C_HDF5.H5Fopen(filename.c_str(), C_HDF5.H5F_ACC_RDONLY, C_HDF5.H5P_DEFAULT);
var gid = C_HDF5.H5Gopen1(fid, "data".c_str());
var dset_id = C_HDF5.H5Dopen1(gid, "table".c_str());
var dspace_id = C_HDF5.H5Dget_space(dset_id);

// Basic ops to make sure we can interact with the file object etc.  FUTURE: make these requirement checks etc.
var rank = C_HDF5.H5Sget_simple_extent_ndims(dspace_id); // should be one
writeln("rank: ", rank);

var simple_extent_npoints = C_HDF5.H5Sget_simple_extent_npoints(dspace_id); // This is nrows
writeln("simple_extent_npoints: ", simple_extent_npoints);

// Before we can read the data we need to know information about its structure.
// Each component has parts of info we'll need to retain for reading.
var dtype_id = C_HDF5.H5Dget_type(dset_id);
var numMembers = C_HDF5.H5Tget_nmembers(dtype_id):uint(32);
var recordSize = C_HDF5.H5Tget_size(dtype_id);
var members:list(PyTableMember);
for i in (0..#numMembers) {
    var idx:uint(32) = i:uint(32);
    var memberName = C_HDF5.H5Tget_member_name(dtype_id, idx):string;
    var memberClassType = C_HDF5.H5Tget_member_class(dtype_id, idx);
    var memberOffset = C_HDF5.H5Tget_member_offset(dtype_id, idx);
    var memberArrayClass = -1;
    var memberArrayLength = 0:uint(64);
    if (C_HDF5.H5T_ARRAY == memberClassType) {
        // get array type, and number of dimensions
        // Any time you open a "Type" you need to close it to release resources
        var array_id = C_HDF5.H5Tget_member_type(dtype_id, idx); // will need to close this
        defer { C_HDF5.H5Tclose(array_id); }
        var super_type_id = H5Tget_super(array_id);
        defer { C_HDF5.H5Tclose(super_type_id); }

        memberArrayClass = C_HDF5.H5Tget_class(super_type_id);
        var ndims = C_HDF5.H5Tget_array_ndims(array_id);
        var dims = [ndims:C_HDF5.hsize_t]; // allocate this and pass pointer to HDF5 api
        C_HDF5.H5Tget_array_dims1(array_id, c_ptrTo(dims), nil);
        memberArrayLength = dims[0]; // we only support rank 1
    }
    var member:PyTableMember;
    member.memberIndex = idx;
    member.memberName = memberName;
    member.memberOffset = memberOffset;
    member.memberClassType = memberClassType;
    member.memberArrayClass = memberArrayClass;
    member.memberArrayLength = memberArrayLength;
    members.append(member);
}

// Now lets print them back out
for member in members {
    writeln("idx:", member.memberIndex, ", name:", member.memberName, ", offset:", member.memberOffset);
}

// Clean up
C_HDF5.H5Tclose(dtype_id);
C_HDF5.H5Sclose(dspace_id);
C_HDF5.H5Dclose(dset_id);
C_HDF5.H5Gclose(gid);
C_HDF5.H5Fclose(fid);
```
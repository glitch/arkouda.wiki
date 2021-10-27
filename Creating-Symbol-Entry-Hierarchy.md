Creating a Hierarchy of Symbol Table Entries to add more complex types etc.

## Hierachy
```
AbstractSymEntry
|-GenSymEntry (should renamed to TypedArraySymEntry)
  |-SymEntry(int, uint(8), bool, etc.)  (should be renamed to PrimitiveTypeArrayEntry)
  |-AdvancedTypeArrayEntry (i.e. DateTime, IPAddress, TimeDelta)

|-CompositeArraySymEntry
  |-SegStringSymEntry
  |-GroupBySymEntry
  |-CategoricalSymEntry

|-GenericObjectSymEntry
```

## Example code
```chapel
use Set;
use Map;

// Internal Types so we don't have to rely on strings
enum EntryType {
    Abstract,  // Root Type
    
    TypedArray, // Parent type for Arrays with a dtype, legacy->GenSymEntry
    PrimitiveTypedArray, // int, uint8, bool, etc.
    ComplexTypedArray,   // DateTime, TimeDelta, IP Address, etc.
    
    Composite, // Parent type for things which are composites of arrays
    SegStringComposite,    // SegString composed of offset-int[], bytes->uint(8)
    CategoricalComposite,  // Categorical
    GroupByComposite,      // GroupBy

    Anything, // Placeholder to stick aritrary things in the map
    Unknown,
    None
}

class AbstractSymEntry {
    var entryType:EntryType;
    var assignableTypes:set(EntryType);
    proc init() {
        this.entryType = EntryType.Abstract;
        this.assignableTypes = new set(EntryType);
        this.assignableTypes.add(this.entryType);
    }

    proc isAssignableTo(entryType):bool {
        return assignableTypes.contains(entryType);
    }
}

class CompositeSymEntry:AbstractSymEntry {
    proc init() {
        super.init();
        this.entryType = EntryType.Composite;
        assignableTypes.add(this.entryType);
    }

    proc doCompositeThing(){
        writeln("\tdoing a CompositeSymEntry thing");
    }
}

class SegStringSymEntry:CompositeSymEntry {
    proc init() {
        super.init();
        this.entryType = EntryType.SegStringComposite;
        assignableTypes.add(this.entryType);
    }

    proc doSegStringThing() {
        writeln("\tdoSegStringThing");
    }

}


proc listAssignmentProps(in entry: borrowed AbstractSymEntry) {
    writeln("entry has type: ", entry.entryType);
    for c in EntryType {
        if entry.isAssignableTo(c){
            writeln("  entry.isAssignableTo(", c, "): ", entry.isAssignableTo(c));
        }
    }
}


var lookup: map(string, shared AbstractSymEntry);

var s = new shared SegStringSymEntry();
var t:CompositeSymEntry = s;
var c = new shared CompositeSymEntry();
var a = new shared AbstractSymEntry();

lookup.add("id_1", s);
lookup.add("id_2", t);
lookup.add("id_3", c);
lookup.add("id_4", a);

for i in 1..4 {
    var id = "id_" + i:string;
    var x:AbstractSymEntry = lookup.getBorrowed(id);
    writeln("id: " + id);
    listAssignmentProps(x);
    select(x.entryType) {
        when(EntryType.Composite) {
            var y:CompositeSymEntry = x:CompositeSymEntry;
            (x:CompositeSymEntry).doCompositeThing(); // This also works
            y.doCompositeThing();
        }
        when(EntryType.SegStringComposite) {
            var y:SegStringSymEntry = x:SegStringSymEntry;
            y.doSegStringThing();
        }
    }
}

```
produces output
```
id: id_1
entry has type: SegStringComposite
  entry.isAssignableTo(Abstract): true
  entry.isAssignableTo(Composite): true
  entry.isAssignableTo(SegStringComposite): true
        doSegStringThing
id: id_2
entry has type: SegStringComposite
  entry.isAssignableTo(Abstract): true
  entry.isAssignableTo(Composite): true
  entry.isAssignableTo(SegStringComposite): true
        doSegStringThing
id: id_3
entry has type: Composite
  entry.isAssignableTo(Abstract): true
  entry.isAssignableTo(Composite): true
        doing a CompositeSymEntry thing
        doing a CompositeSymEntry thing
id: id_4
entry has type: Abstract
  entry.isAssignableTo(Abstract): true
```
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

class AbstractSymEntry {
    var className:string;
    var assignableClasses:set(string);
    proc init() {
        this.className = "AbstractSymEntry";
        this.assignableClasses = new set(string);
        assignableClasses.add(this.className);
    }

    proc isAssignableTo(className):bool {
        return assignableClasses.contains(className);
    }
}

class CompositeSymEntry:AbstractSymEntry {
    proc init() {
        super.init();
        this.className = "CompositeSymEntry";
        assignableClasses.add(this.className);
    }
}

class SegStringSymEntry:CompositeSymEntry {
    proc init() {
        super.init();
        this.className = "SegStringSymEntry";
        assignableClasses.add(this.className);
    }

}

var s = new shared SegStringSymEntry();
writeln("s.className: ", s.className);
writeln("s.isAssignableTo(CompositeSymEntry): ", s.isAssignableTo("CompositeSymEntry"));

var t:CompositeSymEntry = s;
writeln("t.className: ", t.className);
writeln("t.isAssignableTo(SegStringSymEntry): ", t.isAssignableTo("SegStringSymEntry"));

```
produces output
```
s.className: SegStringSymEntry
s.isAssignableTo(CompositeSymEntry): true
t.className: SegStringSymEntry
t.isAssignableTo(SegStringSymEntry): true
```
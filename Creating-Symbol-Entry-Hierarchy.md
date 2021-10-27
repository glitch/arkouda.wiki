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

    proc doCompositeThing(){
        writeln("\tdoing a CompositeSymEntry thing");
    }
}

class SegStringSymEntry:CompositeSymEntry {
    proc init() {
        super.init();
        this.className = "SegStringSymEntry";
        assignableClasses.add(this.className);
    }

    proc doSegStringThing() {
        writeln("\tdoSegStringThing");
    }

}


proc listAssignmentProps(in entry: borrowed AbstractSymEntry) {
    writeln("entry has rawClass: ", entry.className);
    for c in {"AbstractSymEntry", "CompositeSymEntry", "SegStringSymEntry"} {
        writeln("  entry.isAssignableTo(", c, "): ", entry.isAssignableTo(c));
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
    select(x.className) {
        when("AbstractSymEntry") {

        }
        when("CompositeSymEntry") {
            var y:CompositeSymEntry = x:CompositeSymEntry;
            (x:CompositeSymEntry).doCompositeThing(); // This also works
            y.doCompositeThing();
        }
        when("SegStringSymEntry") {
            var y:SegStringSymEntry = x:SegStringSymEntry;
            y.doSegStringThing();
        }
    }
}

```
produces output
```
id: id_1
entry has rawClass: SegStringSymEntry
  entry.isAssignableTo(SegStringSymEntry): true
  entry.isAssignableTo(AbstractSymEntry): true
  entry.isAssignableTo(CompositeSymEntry): true
        doSegStringThing
id: id_2
entry has rawClass: SegStringSymEntry
  entry.isAssignableTo(SegStringSymEntry): true
  entry.isAssignableTo(AbstractSymEntry): true
  entry.isAssignableTo(CompositeSymEntry): true
        doSegStringThing
id: id_3
entry has rawClass: CompositeSymEntry
  entry.isAssignableTo(SegStringSymEntry): false
  entry.isAssignableTo(AbstractSymEntry): true
  entry.isAssignableTo(CompositeSymEntry): true
        doing a CompositeSymEntry thing
        doing a CompositeSymEntry thing
id: id_4
entry has rawClass: AbstractSymEntry
  entry.isAssignableTo(SegStringSymEntry): false
  entry.isAssignableTo(AbstractSymEntry): true
  entry.isAssignableTo(CompositeSymEntry): false
```
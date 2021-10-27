Creating a Hierarchy of Symbol Table Entries to add more complex types etc.

## Hierachy
```
AbstractSymEntry
|-GenSymEntry (should renamed to TypedArraySymEntry
  |-SymEntry(int, uint(8), bool, etc.)  (should be renamed to PrimitiveTypeArrayEntry)
  |-AdvancedTypeArrayEntry (i.e. DateTime, IPAddress, TimeDelta)

|-CompositeArraySymEntry
  |-SegStringSymEntry
  |-GroupBySymEntry
  |-CategoricalSymEntry

|-GenericObjectSymEntry
```
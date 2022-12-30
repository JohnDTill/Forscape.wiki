# Functionality

The symbol resolution needs to support a litany of functions, with good asymptotic complexity. The language features should all be O(1) for a symbol and O(n) for a collection of symbols, while the IDE features will ideally meet this but are less critical. The data structures should support partial compilation, so while a symbol may have external usages, it would be undesireable to reparse every file when one file is updated. And of course, nested allocation should be avoided.

Below is a list of features, with the less critical IDE features italicised.

| Use Case | Solution | Individual Cost | Collection Cost | Notes |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Referencing a variable in the lexical scope chain | Map with key symbol_sel to intrusive linked list (stack, really) of shadowing symbols | O(1) single map lookup | O(n) | |
| Referencing a variable through a member access | Map with key {scope_id, symbol_sel} | O(1) single map lookup | O(n) | scope_id not currently unique across documents (not suitable for multi-file usage), have not considered effect of inheritance |
| Scoped access after re-entering a scope | Make entries for previously defined scope variables in the lexical map when entering a scope | N/A | O(n) whenever entering a scope, where n is number of vars defined in scope | e.g. referencing class variables from the .h in a .cpp file. There is not an obvious O(n) solution for the total cost of a pass, but the current solution is good if you don't re-enter scopes often. This only applies to namespaces currently. |
| Resolve access to predefined variable, e.g. π | Separate map when lexical lookup fails | O(1) | N/A | This adds another dict operation, but seems okay. Could make the global scope not be the most foundational scope to reduce map operations with a space penalty. |
| Implicit mult without spaces, e.g. xy | Check if individual chars are defined | O(n), where n is characters | N/A | The added complexity is trivial- just one missed lookup when trying to parse it as a single identifier. **The current solution does not work for predefined variables as implemented.** |
| Lookup symbol from parse node during the typing phase | Symbol id put on parse node during symbol resolution | O(1) | N/A | symbol_id not currently unique across documents, not suitable for multi-file usage |
| Holding type and value information during the typing phase | Fields on symbol | O(1) | N/A | There is redundancy with the tree, which is probably ok |
| Calculating offsets for interpreter reads/writes | Build a list of usages then have a pass for offsets | O(1) | O(n) | Currently a list of usages is built prior to the static pass, which misses an opportunity to eliminate symbols |
| *Highlighting all usages of a symbol in the current file* | Search over single-file usage list | O(n), where n is total usages of *all* symbols in file | N/A | |
| *Printing all usages of a symbol across all files* | Only supported for single file w/ usage list| O(n), where n is total usages of *all* symbols in file | N/A | NEEDS SOLUTION |
| *Renaming all usages of a symbol across all files* | Only supported for single file w/ usage list | O(n), where n is total usages of *all* symbols in file | N/A | NEEDS SOLUTION |
| *Going to the definition of a symbol* | Field for usage | O(1) | N/A | |
| *Suggesting text for a variable which is defined in the lexical scope* | Scopes defined in linked list | N/A | O(n), where n is number of symbols defined in lexical scope | Possibly should use fuzzy search, possibly make type-appropriate suggestions |
| *Suggesting text for a variable which is defined in a member access* | N/A | | | NEEDS SOLUTION, searching map of all scopes is excessive |
| *Hovering the tooltip to get type, value, and commented information* | Parser links typeset elements to parse nodes, symbol resolution links parse nodes to symbols | O(1) lookup | O(n) construction | Also show units eventually |

So the areas to impove are supporting multi-file use and understanding scoped symbol lookups. Since the parser workload is O(n) for the total number of symbol operations, it should not particularly hurt to have O(n) symbol usage lookup or O(n) suggestions with an overly broad n.

Other notes:
* Currently, function prototypes are required to use a function before the point of definition, e.g. for cyclical function usage
* Cyclical module usage should ideally be possible to the extent the symbol uses are not cyclical, but this has not been considered
* Currently, namespaces are supported on a single-file basis; it is unclear if they would be useful once modules are supported.
* I think the effect of inheritance is quite simply you either have a chained lookup (O(n) where n is scope depth and constant is dict lookup), or populate the child scope with the parent fields (O(n) inheritance where n is symbols in parent scope, constant is dict insertion). I lean towards the latter. Supporting both with a macro toggle is probably feasible. Either way, you end up with worse than O(n) resolution, and I think they each have their pathological use cases.

# The Data Stuctures

## Symbols
In the first case, each file has a list `std::vector<Symbol> symbols` of the symbols. These need to be accessible by the whole program, so they go in the `SymbolTable` class.

## Lexical map
We want to read and declare lexically-scoped symbols in O(1), so we'll use an `FORSCAPE_UNORDERED_MAP<Typeset::Selection, SymbolIndex> lexical_map`. `SymbolIndex` is just a typedef for size_t; since the `symbols` vector is subject to change, symbols must be referenced by index instead of address at the lexical phase. When we go to add a symbol, we need to know if a symbol with that `Typeset::Selection` has already been declared at the specific lexical depth, so the `SymbolLexicalPass` will track the current `size_t lexical_depth`, and the symbols will have a `size_t Symbol::declaration_lexical_depth`. Then if we declare a symbol `x` with index `symbols.size()` and find another symbol `x` with index `3` at a more shallow depth, we'll update the map so that `lexical_map["x"] = symbols.size()`, and use an intrusive link on the new symbol `SymbolIndex Symbol::index_of_shadowed_var = 3` for the new symbol. Then we can create shadowing symbols at deeper lexical depths, and we can replace the symbols at the current lexical depth with the symbols they shadow upon exiting a lexical scope... except that there isn't a mechanism to iterate over the symbols at a lexical depth yet. Iterating over the `lexical_map` or the `symbols` list would not be O(n). Fortunately, we can iterate the current lexical scope in O(n) time for n symbols defined in the scope...

## Scope segments

It would behoove use to think about how lexical scopes relate to the `symbols` list. Consider the following code:
```
a = 1
b = 2
if(a*b > 0){
    c = 3
    d = 4
}
e = 5
```
`a`, `b`, and `e` are all in the same lexical scope, but it is punctuated by the lexical scope with `c` and `d`. However, we could easily do an O(n) traversal over the scope variables using our old pal, the intrusive linked list. We'll have a struct `ScopeSegment` which represents what happens between entering and exiting a scope. This is unsurprisingly stored in `std::vector<ScopeSegment> scope_segments` on the `SymbolTable`.

We need a few fields to make the scope segment useful. Crucially, `SymbolIndex first_sym_index` allows us to define the range of symbols covered by the segment. We can save a word and let the range symbols covered by `scope_segments[n]` have an exclusive end at `scope_segments[n+1].first_sym_index`. That's the symbols covered, but we still need the intrusive links. Upon closing a lexical scope, we need to iterate all the scope segments it contains, then link the new scope segment to the old parent lexical scope. This indicates fields `ScopeSegmentIndex parent_lexical_segment_index` and `ScopeSegmentIndex prev_lexical_segment_index`. And with that, we can iterate the symbols a segment contains, while iterating the segments a lexical scope contains, in order to update the `lexical_map` when a scope closes. Neat!

The scope segments are fairly simple now with just 3 fields to support lexical resolution, but will have more responsibility later.

### Lexical name suggestion

And to a minor extent, later is now! We have almost everything we need to start suggesting words when the user is typing. Given the scope segment they are typing in, we can traverse the previous scope segments, in both the active scope segment and its parent scopes. The only piece we are missing is how to get the active scope segment from the cursor location (a `Typeset::Marker`). Add a scope segment field `Typeset::Marker start_of_selection`, and we can binary search over the `scope_segments` list to find the active scope since the list of scope segments is constructed in order, that is each successive segment corresponds to further towards the end of the file.

## Usages

Several of the IDE features require that for a given symbol, we need to have all of its usages. This is accomplished with a new struct `SymbolUsage` and list `std::vector<SymbolUsage> symbol_usages`. To traverse over the usages of a specific symbol, we'll create an intrusive linked list where the usage has `SymbolUsageIndex prev_usage_index`, and the symbol has `SymbolUsageIndex last_usage_index`. It's straightforward to construct the links while doing lexical resolution, and this gives the capability to easily traverse symbol usages. The usages store a `const Typeset::Selection sel` to link back to the file.

## Replacing index links with pointers

We've built a nice web of intrusive links to let us traverse the symbol table in whatever manner is appropriate. Since the data structures are mutating while doing the lexical symbol resolution, we used index offsets for the links. Unfortunately, those indices are not sufficient to uniquely identify a symbol across multiple documents. Since we are done adding elements to the symbol table lists, it would behoove us to replace the links we've recorderd with pointers. Then we can manipulate symbols without a care for their file of origin.

DO THIS

*I'm not sure about this. Symbols will be used externally, so perhaps the usage list is not finished mutating. I think there will need to be an intrusive linked list to symbol aliases in other files, or store a reference to the symbol table on each symbol and let the usages continue to mutate. Upon thinking it through, I do lean towards changing everything to pointers here.*
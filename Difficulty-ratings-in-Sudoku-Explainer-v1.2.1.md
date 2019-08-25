# Summary
```
1.0: Last value in block, row or column
1.2: Hidden Single in block
1.5: Hidden Single in row or column
1.7: Direct Pointing
1.9: Direct Claiming
2.0: Direct Hidden Pair
2.3: Naked Single
2.5: Direct Hidden Triplet
2.6: Pointing
2.8: Claiming
3.0, 3.2, 3.4: Naked Pair, X-Wing, Hidden Pair
3.6, 3.8, 4.0: Naked Triplet, Swordfish, Hidden Triplet
4.2, 4.4: XY-Wing, XYZ-Wing
4.5 - 5.0: Unique rectangles and loops
5.0, 5.2, 5.4: Naked Quad, Jellyfish, Hidden Quad
5.6 - 6.0: Bivalue Universal Graves
6.2: Aligned Pair Exclusion
6.5 - 7.5: Bidirectioal X-Cycles and Y-Cycles
6.6 - 7.6: Forcing X-Chains
7.0 - 8.0: Forcing Chains, Bidirectional Cycles
7.5 - 8.5: Nishio
8.0 - 9.0: Cell/Region Forcing Chains
8.5 - 9.5: Dynamic Forcing Chains
9.0 - 10.0: Dynamic Forcing Chains (+)
> 9.5: Nested Forcing Chains 
```
# Details
Difficulty ratings are represented by a positive number rounded to the tenths digit.
Rating is formed by
- _Base difficulty_ for the used technique.
- _Complexity modifier_ accounting for details within the used technique.
- _Preceding technique modifier_ accounting for relationship between currently used technique and the technique from the preceding step.

In addition to the rating number, a _rating ordering attribute_ is used to distinguish the preferred technique within the possible techniques that evaluate to the exactly same rating number.

After resolving particular cell to particular value, direct eliminations of the potential values for all 20 cells that share the same Row/Column/Box are always applied and not considered as solving technique.
## GUI
The hints in GUI are given in ascending order considering the above rules.
## Batch processing
The top technique is automatically chosen and applied until the solution is found.
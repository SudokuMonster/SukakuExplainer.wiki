<center>

# Equivalence between Naked Sets, Hidden Sets and Fishy patterns

</center>

This page illustrates the equivalence between three classes of Sudoku solving techniques: **Naked Sets** (Naked Pair, Naked Triplet and Naked Quad), **Hidden Sets** (Hidden Pair, Hidden Triplet and Hidden Quad) and **Fishy Patterns** (X-Wing, Swordfish and Jellyfish). This is an illustration, not a formal proof; and only the equivalence between Naked Pair, Hidden Pair and X-Wing is shown.

It is assumed you already have a good knowledge of Sudoku and Sudoku solving techniques. The solving techniques are **not** explained there.

Just to make things clear: "equivalent" is to be taken in the sense "implementable by the same algorithm".

#### Related pages

[**Sudoku Explainer** - a step-by-step Sudoku solver](SE121---Sudoku-Explainer)  
[Sudoku Explainer FAQ](SE121---FAQ)  
[Some interesting Sudokus for exploring the solving techniques](SE121---Some-interesting-Sudokus)  
[Sudoku on **Wikipedia** - The free encyclopedia](http://en.wikipedia.org/wiki/Sudoku)  
[**Sudoku Susser** - another Sudoku solver](http://www.madoverlord.com/projects/sudoku.t)  
[**Sudoku Assistant/Solver** - another Sudoku solver (in Javascript)](http://www.stolaf.edu/people/hansonr/sudoku/)  
[Sudoku Players' Forums](http://forum.enjoysudoku.com/index.php)  
[Sudoku Programmers' Forums](http://programmers.enjoysudoku.com/www.setbb.com/sudoku/indexe115.html?mforum=sudoku)  

### Illustration of an X-Wing

The following figure illustrates a sample X-Wing in an abstract way.

<pre class="Sudoku">..+..+...
--X--X---
..+..+...
..+..+...
--X--X---
..+..+...
..+..+...
..+..+...
..+..+...
   </pre>

Let's assume the X-Wing is on the value **1** (every step can be generalized to any value). The 81 symbols of the figure above correspond to the 81 cells of the Sudoku, and have the following meanings:

*   "X": the cell has the value **1** as a candidate. In this particular example, the cells R2C3, R2C6, R5C3 and R5C6 have the value 1 as a candidate. (Notation: R<u>2</u>C<u>3</u> means the cell located at the <u>2</u>nd row and <u>3</u>rd column)
*   "-": the cell does not have the value **1** as a candidate. In this particular example, no cell of the rows 2 and 5, except R2C3, R2C6, R5C3 and R5C6, has the value 1 as a candidate.

By definition, the two above constraints defines an X-Wing on the value 1: in the rows 2 and 5, the value 1 only occurs in the same two columns 3 and 6. By applying the X-Wing rule, the remaining symbols have the following meanings:

*   "+": the value **1** can be excluded from these cells (if present)
*   ".": Nothing can be deduced on these cells

Since now, we have just illustrated and explained the X-Wing solving technique. Now, we will show that the _same illustration_, when interpreted in a different way, exactly illustrates and explains the Hidden Pair rule.

### Illustration of an Hidden Pair

When illustrating the X-Wing rule, we chose the value **1**. For the Hidden Pair rule, we will not choose any value, but rather a region (row, column or block), for example, the **first 3x3 block** (again every steps can be generalized to any region). This time, the illustration does _not_ represent the 81 cells of a Sudoku. For the Hidden Pair illustration, the rows and columns have the following meanings:

*   The **9 columns** correspond to the 9 cells of the first 3x3 block.
*   The **9 rows** correspond to the 9 possible values (or symbols) 1 to 9.

Let's show the illustration again:

<pre class="Sudoku">..+..+...
--X--X---
..+..+...
..+..+...
--X--X---
..+..+...
..+..+...
..+..+...
..+..+...
   </pre>

And define the following meanings for the symbols:

*   "X": the cell corresponding to the column _has_ the value corresponding to the row as a potential value. In this particular example, the 3rd and the 6th cell of the block both have the values 2 and 5 as potential values.
*   "-": the cell corresponding to the column _does not have_ the value corresponding to the row as a potential value. In this particular example, no cell except the 3rd and the 6th have the values 2 and 5 as potential values.

Did you follow everything? Let's summarize: our example illustrates a situation where, within a given block, two different values (2 and 5) can only be located in two different cells (the 3rd and the 6th or the block). _This is by definition an Hidden Pair!_

To make the Hidden Pair equivalent to the X-Wing, it suffices to define the remaining symbols as:

*   "+": the value corresponding to the row can be excluded from the cell corresponding to the column. In this particular example, we can exclude all values except 2 and 5 from the 3rd and 6th cells.
*   ".": Nothing can be deduced for the cells and values.

Again, this exactly corresponds to what we do when we apply the Hidden Pair rule.

### What we have shown exactly

Both the X-Wing and the Hidden Pair can be converted to a representation consisting of 9 x 9 "states" (represented by the symbols "X", "-", "+" and "." in the illustrations). The conversion of the X-Wing is quite straightforward. The conversion of the Hidden Pair is more subtle. But in this representation, both solving techniques can be _detected and applied by the same algorithm_.

### Illustration of a Naked Pair

Everything we have applied on the Hidden Pair can also be applied to the Naked Pair. The only difference is that the meanings of the rows and columns of the illustration must be exchanged, compared to the Hidden Pair:

*   The **9 columns** correspond to the 9 possible values (or symbols) 1 to 9.
*   The **9 rows** correspond to the 9 cells of the first 3x3 block.

With this in mind, the equivalence between the X-Wing and the Naked Pair is quite straightforward. This is left as an exercise to the reader.

<pre class="Sudoku">..+..+...
--X--X---
..+..+...
..+..+...
--X--X---
..+..+...
..+..+...
..+..+...
..+..+...
   </pre>

By the way, if X-Wing and Hidden Pair are equivalent, and X-Wing and Naked Pair are equivalent, then Hidden Pair and Naked Pair are equivalent too. The equivalences we have shown between the X-Wing, Hidden Pair and Naked Pair can be extended, using the same representation, to the Swordfish, Hidden Triplet and Naked Triplet, or to the Jellyfish, Hidden Quad and Naked Quad. What I still do not understand is why there are still people and tools out there which pretend that <p align="justify"> is an unsupported HTML feature. Nevertheless, this concludes the proof of equivalence, which, again, is not a formal proof, but an illustration.

<table width="100%">

<tbody>

<tr>

<td align="left">Last update: 2006-04-07</td>

</tr>

</tbody>

</table>
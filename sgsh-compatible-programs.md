## Examples of sgsh-compatible programs

The following are some interesting sgsh-compatible programs.

* [ ] _scatter_: multiple outputs
* [ ] _gather_: multiple inputs
* [X] _paste_: multiple inputs
* [X] _comm_: 2 inputs, up to 3 outputs (file1, file2, both)
* [ ] _grep_: multiple inputs, flags can configure up to 14 different output combinations, that is:
  * matching files (-l) or non-matching files (-L), which can not be combined with the other flags that follow
  * matching pattern in lines (-w, the default) or non-matching lines (-v), each of which can be combined with the following:
    * ignore case distinctions in matching lines (-i)
    * matching parts of a line (-o) or matching a whole line (-x)  
The outputs will be provided in the order of the arguments passed.
* [ ] _fgrep_: Up to two inputs
* [ ] _parallel_: n inputs
* [X] _diff_: 2 inputs
* [X] _join_: 2 inputs
* [ ] _awk_: multiple inputs (specified in the predicate)
* [ ] _sed_: multiple outputs (as arguments to a modified `w` command)
* [X] _sort_: -m: multiple inputs
* [ ] _tar_: up to two outputs (`-cf -` and `-v`)
* [X] _sgsh-wrap_ app [args ...]: Can package an arbitrary program to make it _sgsh_-compatible.  
      This is automatically added by the shell to all non-sgsh programs in multipipe blocks, so that they can take part
      in the negotiation.

Although any program taking multiple files as arguments could be made to receive multiple _sgsh_ inputs, doing so would provide excessive flexibility to negotiations without providing commensurate utility.
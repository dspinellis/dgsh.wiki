## Examples of sgsh-compatible programs

The following are some interesting sgsh-compatible programs.

* [ ] _scatter_: multiple outputs
* [ ] _gather_: multiple inputs
* [X] _paste_: multiple inputs
* [X] _comm_: 2 inputs, up to 3 outputs (file1, file2, both)
* [ ] _grep_: Flags can configure multiple outputs (e.g. matching, non-matching, files, lines, parts)
* [ ] _fgrep_: Up to two inputs
* [ ] _parallel_: n inputs
* [X] _diff_: 2 inputs
* [X] _join_: 2 inputs
* [ ] _awk_: multiple inputs (specified in the predicate)
* [ ] _sed_: multiple outputs (as arguments to a modified `w` command)
* [X] _sort_: -m: multiple inputs
* [ ] _tar_: up to two outputs (`-cf -` and `-v`)
* [ ] _sgsh-wrap_ app [args ...]: Can package an arbitrary program to make it _sgsh_-compatible.  
      This is automatically added by the shell to all non-shsh programs in multipipe blocks, so that they can take part
      in the negotiation.

Although any program taking multiple files as arguments could be made to receive multiple _sgsh_ inputs, doing so would provide excessive flexibility to negotiations without providing commensurate utility.


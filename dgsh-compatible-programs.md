## Examples of dgsh-compatible programs

The following are some interesting dgsh-compatible programs.

* [X] _scatter_: multiple outputs
* [X] _gather_: multiple inputs
* [X] _paste_: multiple inputs
* [X] _comm_: 2 inputs, up to 3 outputs (file1, file2, both)
* [X] _grep_: multiple inputs, multiple outputs
    
    Flags configure the following output channels. The outputs will be provided in the order of the arguments passed.
    * matching line where pattern is found (with no arguments, e.g., `echo hi | grep hi`)
    * matching line where pattern is found (`--matching-lines` for combining with other output channels)
    * count of matches (`-c`)
    * matching files (`-l`)
    * non-matching files (`-L`)
    * matching part of line (`-o`)
    * non-matching lines (`-v`)

    The following combinations of output channels are supported in any order (all combinations and orders have been [tested](https://github.com/dspinellis/dgsh/blob/master/unix-tools/run_all_simple_tests.sh#L188)
):
    * `--matching-lines -c`
    * `--matching-lines -l`
    * `--matching-lines -L`
    * `-c -l`
    * `-c -L`
    * `-l -L`
    * `--matching-lines -c -l`
    * `--matching-lines -c -L`
    * `-c -l -L`
    * `--matching-lines -c -l -L`

* [X] _parallel_: n inputs
* [X] _diff_: 2 inputs
* [X] _join_: 2 inputs
* [ ] _awk_: multiple inputs (specified in the predicate)
* [ ] _sed_: multiple outputs (as arguments to a modified `w` command)
* [X] _sort_: -m: multiple inputs
* [ ] _tar_: up to two outputs (`-cf -` and `-v`)
* [X] _dgsh-wrap_ app [args ...]: Can package an arbitrary program to make it _dgsh_-compatible so that they can take part
      in the negotiation.

Although any program taking multiple files as arguments could be made to receive multiple _dgsh_ inputs, doing so would provide excessive flexibility to negotiations without providing commensurate utility.
## Examples of sgsh-compatible programs

The following are some interesting sgsh-compatible programs.

* _scatter_: multiple outputs
* _gather_: multiple inputs
* _paste_: multiple inputs
* _comm_: 2 inputs, up to 3 outputs (file1, file2, both)
* _grep_: Flags can configure multiple outputs (e.g. matching, non-matching, files, lines, parts)
* _fgrep_: Up to two inputs
* _parallel_: n inputs
* _diff_: 2 inputs
* _join_: 2 inputs
* _awk_: multiple inputs (specified in the predicate)
* _sed_: multiple outputs (as arguments to a modified `w` command)
* _sort_: -m: multiple inputs
* _tar_: up to two outputs (`-cf -` and `-v`)
* _sgsh-wrap_ app [args ...]: Can package an arbitrary program to make it _sgsh_-compatible

Although any program taking multiple files as arguments could be made to receive multiple _sgsh_ inputs, doing so would provide excessive flexibility to negotiations without providing commensurate utility.

## Sgsh negotiation API for compatible programs
```c
/* Each tool in the sgsh graph calls sgsh_negotiate() to take part in
 * peer-to-peer negotiation.
 * The function's return value signifies success (0) or failure (1) of the
 * negotiation phase.
 */
 int sgsh_negotiate(const char *tool_name, /* Input. */
                    int channels_required, /* How many input fds the process can read from.*/
                    int channels_provided, /* How many output fds the process can write to. */
                                     /* Return values. */
                    int **input_fds,  /* Input file descriptors. */
                    int *n_input_fds, /* Number of input file descriptors. */
                    int **output_fds, /* Output file descriptors. */
                    int *n_output_fds); /* Number of output file descriptors. */
```

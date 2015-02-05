## Examples of sgsh-compatible programs

The following are some interesting sgsh-compatible programs.

* _scatter_: multiple outputs
* _gather_: multiple inputs
* _comm_: 3 outputs (file1, file2, both)
* _grep_: 2 outputs (matching, non-matching)
* _parallel_: n inputs
* _diff_: 2 inputs
* _join_: 2 inputs
* _awk_: multiple inputs (specified in the predicate)
* _sed_: multiple outputs (as arguments to a modified `w` command)
* _sort_: -m: multiple inputs
* _sgsh-wrap_ app [args ...] 

## Sgsh negotiation API for compatible programs
```c
/* Each tool in the sgsh graph calls sgsh_negotiate() to take part in
 * peer-to-peer negotiation. A message block is circulated among tools
 * and is filled with tools' I/O requirements. When all requirements are in 
 * place, an algorithm runs that tries to find a solution that satisfies
 * all requirements. If a solution is found, pipes are allocated and
 * set up according to the solution. The appropriate file descriptors
 * are provided to each tool and the negotiation phase ends.
 * The function's return value signifies success or failure of the
 * negotiation phase.
 */
 int sgsh_negotiate(const char *tool_name, /* Input. */
                    int unique_id,        /* Identifier. (Distinguish multiple 
                                        appearances of same tool.) */
                    int channels_required, /* How many input channels can take.*/
                    int channels_provided, /* How many output channels can provide. */
                                     /* Output: to fill. */
                    int *input_fds,  /* Input file descriptors. */
                    int n_input_fds, /* Number of input file descriptors. */
                    int *output_fds, /* Output file descriptors. */
                    int n_output_fds); /* Number of output file descriptors. */

/* If negotiation is successful, tools configure input and output 
 * according to the provided file descriptors and then they call
 * sgsh_run to signal that they have set their input/output and
 * are ready for execution (or that they failed) by setting 
 * PROT_STATE_RUN or PROT_STATE_ERROR. An algorithm
 * verifies that all tools completed this stage too successfully 
 * and the function returns success or failure.
 */
int sgsh_run(int unique_id);
```

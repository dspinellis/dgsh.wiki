* _Multipipe_ blocks are delimited by `{{` and `}}`.
* All _sgsh_-compatible processes executing within a _multipipe_ block or connected via a pipe at one of its two ends are setup to participate in an [sgsh negotiation](Negotiation algorithm).
* Within a _multipipe_ block asynchronously executed commands add their inputs and outputs to the inputs and outputs the block can accommodate.
* Compound commands (`{}`, `if`, `while`, `case`, `for` etc.) and sub-shells within _multipipe_ blocks have one input and one output, and act as barriers to the _sgsh_ negotiation. (Commands executing within them are not taking part in it.)
* A _multipipe_ block inherits the excess input and output file descriptors created within it.  These are file descriptors left unconnected by the sgsh negotiation.

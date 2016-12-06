* _Multipipe_ blocks are delimited by `{{` and `}}`.
* All _dgsh_-compatible processes executing within a _multipipe_ block or connected via a pipe at one of its two ends are setup to participate in an [dgsh negotiation](Negotiation algorithm).
* Within a _multipipe_ block asynchronously executed commands add their inputs and outputs to the inputs and outputs the block can accommodate.
* Compound commands (`{}`, `if`, `while`, `case`, `for` etc.) are not allowed in multiple blocks.
* All processes in or connected to a _multipipe_ block have to satisfy their IO requirements for a solution to be acceptable.
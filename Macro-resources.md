# Macro Papers

- [Parsing Reflective Grammars](http://www.ccs.neu.edu/home/pauls/prg.pdf)

  A paper by Paul Stansifer, who worked on Rust's macro system, about extending grammars in a fixed scope way. This is important if we want something like reader extensions, so the user can extend the language at the read-level, not just the parse-level.

- [Macros that Work Together](http://www.cs.utah.edu/plt/publications/jfp12-draft-fcdf.pdf).

  Describes the essence of racket's macro system. One of the easier macro papers to read. Lot's of the names and structure of sweet.js is modeled after this presentation. Describes much more features than we've currently implemented.

- [Macros that work](http://mumble.net/~jar/pubs/macros_that_work.ps).

  One of the early seminal papers on hygiene, talks about `syntax-rules`.

- [Syntactic abstraction in scheme](http://www.cs.indiana.edu/~dyb/pubs/LaSC-5-4-pp295-326.pdf).

  Another seminal paper, describes how to implement `syntax-case`. 

- [Macro-by-example: Deriving syntactic transformations from their specifications](http://www.cs.indiana.edu/ftp/techreports/TR206.pdf).

  Describes how to implement macro-by-example (the pattern matching stuff). Doesn't address hygiene.

- [Honu: Syntactic Extension for Algebraic Notation through Enforestation](http://www.cs.utah.edu/plt/publications/gpce12-rf.pdf)

  Recent paper on macros for expression-based languages. The expansion algorithm of sweet.js has been taking cues from honu recently. Should eventually allow infix operators.
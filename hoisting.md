# var hoisting

var bindings must be renamed to maintain hygiene but hoisting complicates this a bit. Some examples:

Just a normal hoisted var (no macros).

    function myFunction(x) {

      (function() {
        log(x) // undefined
        var x = 42
      })()

    }

The outer `x` is being renamed (by the hygiene algorithm) so the inner must be renamed as well (otherwise the `x` in log would be bound to the `x` outside the function).

Hoisted var with param (no macros).

    (function(x) {
      log(x) // "foo"
      var x = 42
    })("foo")

To keep JS semantics, the `x` in log must be bound to the param. We can do this by deferring to the normal hoisting semantics as long as all the renames of `x` are the same. 

One might think you could just rename the param upto the var binding and then give a different name to the var binding and use this for the rest of the function but that doesn't work because of nested functions:

    (function(x) {
      function bar() {
        log(x)
      }
      bar()   // "foo"
      var x = 42
      bar()   // 42
    })("foo")

So if we see a var binding with a name that is the same as an immediate function param, the var binding keeps the same rename as the param. Otherwise we give a fresh rename to the var binding and apply the rename to the entire enclosing function body.

Ok, now macros. With the `genvar` macro defined as:

    macro genvar {
      case () => {
        var x = 42;
        log(x);
      }
    }

    (function(x) {
      log(x)    // "foo"
      genvar()  // 42
      log(x)    // "foo"
      var x = 42
      log(x)    // 42
    })("foo")

This seems like the correct behavior. A var binding introduced by a macro should be distinct. So var bindings introduced by a macro call are renamed but only in the expansion, *not* the surrounding scope.

## analogy to internal definitions

So, Racket/scheme has a similar form to `var` with `define`. A define binding extends to the entire "function" scope. So there are some complications in maintaining hygiene in the presence of `define`. 

In particular for racket:

  - internal definitions can bind:
    - macros
    - run-time values
  - internal definitions can shadow bindings from environment

Translated example from 2012 paper:

    function cookOmelette(eggs) {
      macro varBox {
        case ($id:ident) => {
          var $id = [];
        }
      }
      varBox (bestEggs);
      varBox (leftOvers);
      takeBestEggs(eggs, bestEggs, leftOvers);
      return makeOmelette(bestEggs);
    }

So this shows here that a form that might just be an expression (`varBox (bestEggs)`, on expansion turns out to be a `var`. This means that if we wanted to manually hoist (scheme translates all `define` forms into `letrec`) we have to expand the body of function.

However, because in scheme macros can be defined at any point of the body you can't expand right hand sides of `define`.

    function foo() {
      var x = thunk(2+2);
      macro thunk {
        case ($e:expr) => {
          (function () { return $e; })
        }
      }
    }

You can't expand `thunk` until you've loaded the `thunk` macro definition. 

But it is impossible to defer the expansion of `var` forms in JS because they have no delimiters around their RHS. 

So I think this means that macros must be defined before their use. Which means that in sweet.js the thunk example will result in a run-time error ("thunk" is undefined).

The reason we can't just scan the entire body for the keyword "macro" is that we might have something like this:

    function foo() {
      var x = thunk(2+2);
      callSpecialMacro {
        macro thunk {
          case (...) => {...}
        }
      } 
    }

What should be the scope of the `thunk` macro? It totally depends on the definition of `callSpecialMacro`. 

## renaming var idents

Due to the structure of the `var` form we have a complicated time finding all the identifiers to rename:

    var x = <expr>, y = <expr>

Need to mark both `x` and `y` for rename but how does the algorithm find `y`? Must expand the RHS of `x =` but when to stop consuming tokens? Actually need to parse!

Wait...might not actually be that bad. The reader structure might help.

    var x, y, z;

Just consume ident comma ident etc.

    var x = 2+4*2;

Consume until `;`

    var x = foo(2,3);

Ident followed by delim (1 or more) is either a run-time function or macro invocation. Can just skip over the delims until `,` or `;`.

    var x = foo(2,3), y = bazMacro (42,2) {"foo"; "bar"}, z = 42;

The key idea is that when we see `var x = ` keep consuming tokens skipping over delimiters to find the next `,` or `;`. Following the comma we'll either see an ident or `ident = ...` and we can repeat.

There is some complication with ASI. Not sure but ASI might force us to expand macros. Otherwise wouldn't be able to deal with:

    var x = myMac (42)
    {2}, z = 4

Should that be treated as:

    var x = myMac (42) {2}, z = 4

where myMac consumes two delimiters or:

    var x = myMac (42);
    {2}, z = 4

With z being in the enclosing environment.

Note that even though this allows us to find the end of a var statement any macros in the var form must be defined before we scan the `var` form (so we know how many delimiters to consume). 





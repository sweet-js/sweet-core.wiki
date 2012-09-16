# var hoisting

(note: some of this is already outdated, will revise)

## revised hygiene algorithm for var

    expand =
      // function definition case. for simplicity assume 
      // single param and single var in function body
      case (fn, param, body) =>
        // create a new name
        newName = fresh()

        // rename the param
        newArg = rename(param, param, newName)

        // rename the the param in the body
        renamedBody = rename(body, param, newName)

        // (1) push a dummy rename into the body
        // (this marks the point in the rename stack where any var
        // renames should go)
        dummyName = fresh()
        renamedBody = push_dummy_rename(renamedBody, dummyName)

        // expand the body
        expandedBody = expand(renamedBody)


        // (2) get the var from the expanded body. 
        //     getVar does not enter nested function bodies
        varArg = getVar(expandedBody)

        // (3) to deal with hoisting only rename the body with 
        //     the var if var is not resolve equal to the function 
        //     parameter
        if (resolve(varArg) !== resolve(param))
          // (4) replace the dummy reanme we generated earlier
          //     with the var rename
          var newRename = fresh();
          varArg = swap_dummy_rename(varArg, varArg, newRename, dummyName)
          renamedExpandedBody = swap_dummy_rename(expandedBody, varArg, newRename, dummyName)

        return (fn, newArg, renamedExpandedBody)


This assumes that macro definitions always come first in the function body. If we want to mix macro definitions and var statements like:

    function() {
      var x = m(42)
      macro m ($x) => { ... }
    }

we would need `local-expand`. But I'm not sure we can do that and still find all the var bindings since I think the `getVar` function will break because we can't find the end of a `var` statement in the presence of unknown macros.

## examples

    function(x) {
      log(x);
      var x = 42;
    }

Every `x` is the same after renaming.

    var y = "foo"
    function(x) {
      log(y);
      var y = 42;
    }

Will log `undefined` since the `y` inside the function is renamed separate from the external `y`.

    macro m () => { var x = "foo" }
    function(x) {
      log(x)
      m()
    }

The `x` introduced by `m` will have different rename than the param `x` so the function will log its parameter. (note that marks don't come into play here).

    macro m ($x) => { var $x = "foo" }
    var y = 42;
    function(x) {

      log(x)
      m(x)
      log(x)

      log(y)
      m(y)
      log(y)
    }

Since the identifier is provided to the macro, the marks/renames are consistant. So, the first log of `x` prints the parameter and the second log prints "foo". The first log of `y` prints `undefined` and the second log prints "foo".

If the macro definition is in a function body:

    function(x) {
      macro m () => { var x = "foo" }
      log(x)
      m()
      log(x)
    }

The mark on the `var x` is ignored since it comes last (after all renamings have already been applied). So after `m` is expanded the introduced `var x` is resolve equal to the param `x`. Which means that no additional renaming takes place: `var x = "foo"` behaves like a redeclaration of the param and the second log of `x` prints "foo".

So...it's a bit subtle.
 
If we don't introduce a var binding in a macro def:

    function(x) {
      macro m () => { x = "foo" }
      log(x)
      m()
      log(x)
    }

Again the mark is ignored (since it comes after all renamings) and the second log is "foo".

    function(x) {
      macro m ($e:expr) => { $e }
      m(var x = 42) 
    }

This is fine, renames match up. No marks.

From Flatt 2012 (manual renames applied as _#, everything was `x`):

    function foo(x_1) {
      macro n ($x) => { var x_1 = $x + x_1 }
      macro n' ($x) => { function(x_1) { return $x + x_1 } }

      n (1)
      -> var x_1 = 1 + x_1
      n (x_1)
      -> var x_1 = x_1 + x_1

      n' (1)
      -> function(x_2) { return 1 + x_2; }
      n' (x_1)
      -> function(x_2) { return x_1 + x_2; }
    }

Compare with no param in the outer function:

    var x = 42;
    function foo() {
      macro n ($x) => { var x = $x + x }
      macro n' ($x) => { function(x) { return $x + x } }

      n (1)
      -> var x_1 = 1 + x_1
      n (x)
      -> var x_1 = x + x_1

      n' (1)
      -> function(x_1) { return 1 + x_1; }
      n' (x)
      -> function(x_1) { return x + x_1; }
    }

With nested functions:

    function() {
      function foo(x) {
        return x;
      }
      var x = 2;
    }

This is where the dummy rename is critical. The `x` inside `foo` is given a dummy rename and when `foo` is expanded the param `x` rename is pushed on top. When we go back to swap the dummy rename with the `var x` rename, the var rename is placed below the param rename.

Do macro definitions complicate this at all?

    function() {
      macro m () => { x = 2 }
      var x = 2;
    }

Should be fine.

## musings (old, just for reference)


    function() {
      var x = 42;
      function() {
        log(x)
        var x = "foo"
      }
    }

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





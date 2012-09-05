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
      genvar()  // logs 42
      log(x)    // "foo"
      var x = 42
      log(x)    // 42
    })("foo")

This seems like the correct behavior. A var binding introduced by a macro should be distinct. So var bindings introduced by a macro call are renamed but only in the expansion, *not* the surrounding scope.

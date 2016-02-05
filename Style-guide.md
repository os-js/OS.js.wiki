Look at the source code to get a better understanding of the code style.

OS.js comes with utilities to ensure you follow the style guides correctly.

Run `grunt jscs` to check your style for errors, and `grunt jshint` for general errors.

Run `grunt csslint` for CSS checks.

## General

* Use 'use strict'
* Make sure code is 100% linted with jshint
* Use closure to wrap your files
* Two spaces for indent (**no tabs**)
* `var camelCase` variable names
* `function camelCase` method names
* `function CamelCase` constructors/classes
* `var CONSTANT` for constants
* Always add License header to source file
* Filenames are always in lowercase. If camel-cased, separate with dash. Example: *SomeName* = *some-name*
* Brackets are kept on the same line
* Spaces in statement parentheses
* Always use `===`
* Don't use `var MyFunction = function() {}`

## CSS

```css

#MyID {
  rule: property;
}
  #MyID > .sub-item {
    rule: property;
  }

.some-class {
}

```

## Javascript

```javascript

(function(NamespaceAlias) {
  var SOME_CONSTANT = 666;

  /**
   * Functions
   */
  function doSomething(foo) {
    function innerFunction() {
      return 'bar';
    }

    var result = null;
    if ( typeof foo !== 'undefined' ) {
      result = innerFunction();
    }
    return result;
  }

  /**
   * Namespace definitions
   */

  window.MyNamespace = window.MyNameSpace || {};
  MyNameSpace.ChildSpace = MyNameSpace.ChildSpace || {};

  function myPublicMethod() {
  }

  MyNameSpace.ChildSpace.publicMethod = myPublicMethod;

  /**
   * Classes
   */
  function MyClass() {
  }

  MyClass.staticMethod = function() {
    return true;
  };

  MyClass.prototype.getData = function() {
    function getBaz() { // Inner function
      return 'cthulu';
    }

    return {
      foo: 'bar',
      baz: getBaz()
    };
  };

  /**
   * Child Classes
   */
  function MyChildClass() {
    MyClass.apply(this, arguments);
  }

  MyChildClass.prototype = Object.create(MyClass.prototype);
  MyChildClass.constructor = MyClass;

  MyChildClass.prototyoe.something = function(callback) {
    function asyncFunction(cb) {
      cb('Error message', {result: 'data'});
    }

    asyncFunction(callback);
  };

})(Include.Some.Namespace);

```
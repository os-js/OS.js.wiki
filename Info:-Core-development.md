If you are making changes to the core (backend and frontend code) make sure to follow these simple rules

* No tabs -- use 2 spaces
* Class names starts with uppercase letter (CamelCase)
* Method names starts with lowercase letter (camelCase)
* Function names also starts with lowercase letter (camelCase)
* Variable names also starts with lowercase letter (camelCase)
* No global variables!
* Use exceptions!

Example of accepted coding style:

```javascript
/**
 * This is a comment
 */
(function() {

  // This is a class of some sort
  var MyClassName = function(name, items) {
    if ( !name ) throw "MyClassName constructor expects 'name'!";

    items = items || 10;

    this._name = name;
    this._data = [];

    var i = 0, l = items;
    for ( i; i < l; i++ ) {
      this._data.push('Something ' + i);
    }
  };

  MyClassName.prototype.getData = function(toString) {
    var data = {
      name: this._name,
      data: this._data
    };

    return toString ? JSON.stringify(data) : data;
  };

  // Namespace
  window.MyNamespace = window.MyNamespace || {};
  MyNamespace.MyClassName = MyClassName;

  // Run
  window.onload = function() {
    console.log((new MyNamespace.MyClassName('Anders')).getData(true));
  };

})();
```
# Automatic

When passing objects between the interpreters:
* JavaScript to Python conversion is automatic and by copying
* Python objects are passed by reference to JavaScript as a `PyObject`
  * they can be automatically converted to JavaScript when the context permits it - as governed by the `Symbol.toPrimitive()` rules - for example in `+a + 2` if `a` is a `PyObject` containing a number, it will be automatically converted to a JavaScript `number`
  * they can be explicitly converted to JavaScript by calling `.toJS()`
  * they can be directly interacted with it - for example if a `PyObject` is a Python `list`, then JavaScript can directly call its `append` method

Functions also can be freely passed between the two interpreters. Every time a cross-language function is called, it is executed by the corresponding interpreter. Their arguments will be converted according to the same rules.

# Explicit

## JavaScript to Python

A `PyObject` can be created by calling `PyObject.fromJS()`:

```js
const py = PyObject.fromJS({ name: 'label', value: 42 });
```

* A number becomes an int when it has no decimal part or a float when it has one
* A BigInt becomes an int
* A bool becomes a bool
* Undefined and null become None
* A string becomes an unicode string
* An array becomes a list
* An object becomes a dictionary
* A PyObject or a proxified PyObject is always passed by reference and reverts to its Python type
* A Buffer becomes a bytearray
* A JS function (including a native function) becomes a callable pymport.js_function

This conversion is by copy.

Additionally, there are explicit constructors by Python type:
  * `PyObject.int()`
  * `PyObject.float()`
  * `PyObject.string()`
  * `PyObject.dict()`
  * `PyObject.list()`
  * `PyObject.tuple()`
  * `PyObject.set()`
  * `PyObject.frozenSet()`
  * `PyObject.slice()`
  * `PyObject.bytes()`
  * `PyObject.bytearray()`
  * `PyObject.memoryview()`
  * `PyObject.func()`

All of these copy the data except `PyObject.memoryview()` which creates a view for the data which becomes referenced in Python. This is the only case in which the Python GC can hold a V8 object. The V8 object won't be freed until Python has released it.

***[New in 1.2]*** When creating a Python callable from a JavaScript function, the JavaScript function will be called from Python with all of its arguments being `PyObject`s. If calling through a proxified method, all of its arguments will also be proxified.

## Python to JavaScript

JavaScript can directly interact with a `PyObject` - refer to [Using PyObjects directly](./Using-PyObjects-directly) and [Using proxified PyObjects](./Using-proxified-PyObjects).

Additionally, a native JavaScript object can be created by calling `.toJS()` (or `.valueOf()` which is equivalent):
* A `float` becomes a `number`
* An `int` becomes a `number` if it is in the safe integer number range or a `BigInt` otherwise
* A `bool` becomes a `bool`
* `None` becomes `null`
* An unicode string becomes a `string`
* A `list` or a `tuple` become an `array`
* A `dict` becomes an object
* Any object implementing the Buffer Protocol - `bytes`, `bytearray` or a `memoryview` - becomes a `Buffer`. The memory referenced by the `Buffer` is a copy of the Python memory
* A callable becomes a native (binary) function that references a trampoline which converts arguments and invokes the Python function
* A module becomes an object
* Everything else remains a PyObject

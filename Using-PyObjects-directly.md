A `PyObject` can be used from JavaScript as follows:

```js
import { pymport } from "pymport";

// Python: import numpy as np
// np is a PyObject
const np = pymport("numpy");

// Python: a = np.arange(15).reshape(3, 5)
// a is a PyObject
const a = np.get("arange").call(15).get("reshape").call(3, 5);

// Python: a = np.ones((2, 3), dtype=int16)
// np.get('int16') is a PyObject
// (if the last argument is a plain JS object, it is considered a kwargs argument)
const b = np.get("ones").call([2, 3], { dtype: np.get("int16") });

// Python: print(a.tolist())
// PyObject.toJS() converts to JS
console.log(a.get("tolist").call().toJS());
```

A `PyObject` can be used directly by calling
* `.get()` to use the Python member operator `.`
* `.call()` to invoke a Python callable
* `.item()` to use the Python subscript operator `[]`
* As JavaScript does not have operator overloading, all overloaded operators must be called explicitly, for example adding numpy arrays:
  ```js
  const sum = a.get('__add__').call(b);
  ```

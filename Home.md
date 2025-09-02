# Overview

![Architecture Overview](https://raw.githubusercontent.com/mmomtchev/pymport/main/overview.svg)

`pymport` allows you to transparently use Python libraries from Node.js. It contains a fully self-contained embedded Python interpreter. It can also be built to use an existing external Python installation.

Two two interpreters share the same main thread and memory space. Python objects and V8 objects remain separate. V8 can access Python objects which have a `PyObject` type, while Python cannot access V8 objects. Python objects referenced from JavaScript must be freed by the V8 GC before being marked as available from the Python GC.

When passing objects between the interpreters:
* JavaScript to Python conversion is automatic and by copying
* Python objects are passed by reference to JavaScript as a `PyObject`, refer to [Using PyObjects directly](./Using-PyObjects-directly) and [Using proxified PyObjects](./Using-proxified-PyObjects)
* There is a loose types equivalence between Python and JavaScript allowing to transform variables, refer to [Types equivalence](./Types-equivalence), including the section of passing functions and handling exceptions
* Inline Python is also supported through [pyval](./Inline-Python)
* ***[New in 1.3]*** Read about asynchronous execution and multithreading in [Asynchronous and background Python](./Async)

Functions also can be freely passed between the two interpreters. Every time a cross-language function is called, it is executed by the corresponding interpreter. Their arguments will be converted according to the same rules.

## Importing user modules from the current directory

`pymport` is made for using Python libraries in Node.js. When importing Python modules, by default `pymport` will search only the library paths.

In order to import a user module from the current directory, or any other user directory, you can set the `PYTHONPATH` variable *before* initializing Python.

From the code itself, you can add the path to `sys.path`:

```js
import { pymport } from 'pymport/proxified';

const sys = pymportProxified('sys');
// Insert at position 1 as in Python position 0
// is usually the current directory
sys.path.insert(1, __dirname);
```

# Known Issues

- [#74](https://github.com/mmomtchev/pymport/issues/74), The V8 GC takes into account the memory held by a `PyObject` when it is initially referenced in JS but not its eventual growth after being referenced
- [#77](https://github.com/mmomtchev/pymport/issues/77), Loading and unloading `pymport` leaks memory
- [#3](https://github.com/mmomtchev/pymport/issues/3), `PyObject`s are leaking memory in synchronous loops
- [#19](https://github.com/mmomtchev/pymport/issues/19), Python 3.11 and npm 6 (Node.js 14.x) does not support rebuilding from source
- [#30](https://github.com/mmomtchev/pymport/issues/30), Using an external Python interpreter compiled against OpenSSL 3.0 on recent distributions (Ubuntu 22.04 for example) is not compatible with Node.js 16.x and results in a crash when loading modules that depend on SSL (numpy for example)
- [#44](https://github.com/mmomtchev/pymport/issues/44), Cannot load built-in modules with binary code when using Python 3.11.1 on Windows
- [#75](https://github.com/mmomtchev/pymport/issues/75), Background Python operations can block the event loop
- [#103](https://github.com/mmomtchev/pymport/issues/103), When using the Node.js debugger, stepping over the final iteration of a loop that uses a Python iterable - such as `for (const pyObject of pyList)` - may lead to a crash of V8
- [#396](https://github.com/mmomtchev/pymport/issues/396), Certificate chain validation problems on macOS - `SSL: CERTIFICATE_VERIFY_FAILED` - if OpenSSL homebrew is not installed

# Future Plans

*   (longer term) Generate TypeScript bindings from the Python modules
*   (longer term) **Using Node.js packages from Python**, ie, an eventual *`jimport`* project, is currently blocked by [PR#4352](https://github.com/nodejs/node/pull/43542)

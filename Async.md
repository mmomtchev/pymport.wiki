***[New in 1.3]*** 

Full multi-threading safety is guaranteed and `worker_thread`s are supported.

# Asynchronous execution

Asynchronous calling of Python functions in a background thread is possible by using `callAsync`.

In this case Python will run in one of the libuv worker threads.

You should be aware that:
* The Python interpreter is single-threaded and two threads cannot simultaneously run Python code. Well-written native extensions such as `numpy` will release the lock when running C/C++ code to allow for parallel execution. This means that if JavaScript calls asynchronously a Python function, all attempts at accessing a `PyObject` will block until that function has released the Python Global Interpreter Lock. This is a Python restriction that cannot be avoided.
* `pymport` will also release the GIL when the Python code has re-entered JavaScript by calling a passed JavaScript callback.
* When calling JavaScript from a background thread, this thread will block until V8 is available to run the callback - as V8 is not preemptive. While waiting, the GIL won't be held, allowing for other Python code to run.
* Unlike JavaScript, Python threads share the same memory storage - this means that `worker_thread`s will share one Python environment. As Python supports multiple interpreter instances, this can eventually no longer be the case in a future version.
* Zero-copy transfers of `PyObject`s between `worker_thread`s are not yet supported - but are planned.

# JavaScript `async` / `await`

Using `async` JavaScript functions is supported as well as awaiting Promises returned from asynchronous execution of Python code. However when passing an async callback to Python, Python won't be able to process the returned Promise and won't be able to handle its return value.

# Python `asyncio`

Python's own `asyncio` is still not supported.
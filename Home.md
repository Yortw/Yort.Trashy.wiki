Welcome to the Yort.Trashy wiki!

What would you like to do today?

* Easily implement the dispose pattern correctly via inheritance (easiest), including "thread-safety" and "idempotency".
* Almost as easily implement the dispose pattern correctly via composition (more work, allows other base classes), including "thread-safety" and "idempotency".
* IIsDisposable interface for components that want to expose their disposed status
* Dispose objects easily, i.e ignore nulls, avoid manually casting to IDisposable, optionally suppress errors during disposal.
* Dispose collections of items
* Inherit from and use ReferenceCountedDisposableBase to prevent being disposed too early.
* Track and log disposable object instances, including those that are not properly (explicitly) disposed

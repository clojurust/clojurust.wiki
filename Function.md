# `Function`: clojure::rust::Function

This contains all implementation of an anonymous function with various arities.

## API
```
new()
    -> Function {} // Create an empty SImplementation list

get(&self,
    arity: usize)
    -> Option<SImplementation> {}

higher(&self)
    -> Option<usize> {}

add(&self,
    arity: &usize,
    func: fn(Vector<fn(&[Arc<Object>]) -> Arc<Object<'i>>>))
    ->
```

## SImplementation details
* `higher`: `Optional<usize>` Higher arity defined.
* `implementation`: map of `SImplementation`s indexed by arity.

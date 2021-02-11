# `Function`: clojure::rust::Function

This contains all implementation of an anonymous function with various arities.

## API
```
new() 
    -> Function {} // Create an empty Implementation list

get(&self, 
    arity: usize) 
    -> Option<Implementation> {} 

higher(&self) 
    -> Option<usize> {}

add(&self, 
    arity: &usize, 
    func: fn(Vector<fn(&[Arc<Object>]) -> Arc<Object<'i>>>)) 
    ->
```

## Implementation details
* `higher`: `Optional<usize>` Higher arity defined.
* `implementation`: map of `Implementation`s indexed by arity.

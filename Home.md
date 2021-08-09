Welcome to the redux-rs wiki!

## What does it mean to be flexible

Every aspect of the design is a trait:
- `Reducer`
- `Middleware`
- `Subscription`
- `Storage` (the main trait for `Store`)

So one can use any given implementation.
The library provides some already (basically, closures and `Store`).
But one can implement for their own types.

## Design of the given concrete types

Basically, `Store` is `Storage` (and maybe any `Storage` should be `Reducer`?).
`Store` is implemented as having a state, a `Reducer` and two vectors of boxed (so that we can have things of different types) `Middleware`s and `Subscription`s.

## Feature: `cursive`

The idea is to define `Storage` for `Cursive` and use `s.user_data()`, etc. for holding a `Storage`. Some things though:
- `cursive` allows any type to be given as user data, so we can only enforce having a `Storage` at runtime.
- So the implemented trait would have to hold complete responsibility of the data.

## Naming

I like the idea of ["reducing gears"](https://en.m.wikipedia.org/wiki/Epicyclic_gearing).
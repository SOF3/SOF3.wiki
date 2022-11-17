In languages like JavaScript, "what color is your function" refers to a simple black and white: is it sync or async?
People make a big deal out of this topic and brought about concepts such as fibers.

Nonetheless, sync and async are not the only colors we have.
In OOP languages, setters, fluent setters and non-mutating (cloning) setters are a dimension of colors;
in Go, whether a function may propagate errors is another dimension.
But few are as colorful as Rust.
In this article, I will go through a few colors that have caused true annoyance to me,
as well as why... well, why I still love our colorful ~~and inclusive~~ language.

## Async
Yep, continue with the old story first.
The story of async is actually a bit better in Rust.
Thanks to the `#[must_use]` attribute,
it is easier to spot this bug as you would have in JavaScript:

```js
async function flush() {
    for(const message of buffer) {
        await send(message)
    }
}

flush()
process.exit(0) // we stopped the process before it finished flushing
```

## Errors
In Go, developers constantly struggle whether to make an interface
return `Value` or `(Value, error)`
(let's not get started on how terrible Go interfaces are without type classes).
Rust brings this even further &mdash;
instead of an `error` type, each crate (or module, depending on the scenario)
declares their own error types, which the developer has to manually convert for every case.

## Mutability
Mutability is probably one of the worst problems with ergonomics in Rust.
While mutable references (`&mut T`) are a subtype of shared references (`&T`),
they are often used in invariant context:

```rs
fn foo(input: &Input) -> &Output;
```

Since inputs are contravariant and outputs are covariant,
to get a mutable output, there is no way but to create a separate function:

```rs
fn foo_mut(input: &mut Input) -> &mut Output;
```

This pattern is common in types that expose getters, such as `[T]::get`/`[T]::get_mut`,
as well as traits such as `Fn`/`FnMut`, `Index`/`IndexMut`, `Deref`/`DerefMut`, etc.

This problem is explored in [RFC #414](https://github.com/rust-lang/rfcs/issues/414),
which is among the oldest RFCs from 2014.
Unfortunately it seems little attention has been paid to study this.

Wait... now that we mentioned `Fn` and `FnMut`, how could we forget `FnOnce`?
In fact, there is also [an RFC](https://github.com/rust-lang/rfcs/issues/997)
regarding `IndexMove` and `DerefMove` as well.

## Panic


## Safety


## Const

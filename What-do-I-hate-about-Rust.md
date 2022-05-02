I have presented too much Rust fandom in the past.
Time for some hate!

(I still love Rust, but I need an archive for the things I don't like about it)

## Primitives are not really primitive
[Why is `bool` not an `enum Bool { False, True }`?](https://github.com/rust-lang/rfcs/issues/348)
[Why is `str` not a `struct Str([u8]);`?](https://github.com/rust-lang/rfcs/issues/2692)


## The `!` operator
```rs
if !matches!(value, Enum::Variant) {
    panic!("Do you think value matches Enum::Variant or not here, \
        if you didn't know Rust?");
}
```

An alternative is to use `condition.not()`, but that requires `use std::ops::Not` everywhere.

What about `condition == false`? [Thanks so much clippy.](https://rust-lang.github.io/rust-clippy/master/index.html#bool_comparison)
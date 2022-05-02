I have presented too much Rust fandom in the past.
Time for some hate!

(I still love Rust, but I need an archive for the things I don't like about it)

## Primitives are not really primitive
Why is `bool` not an `enum Bool { False, True }`?
Why is `str` not a `struct Str([u8]);`?

## The `!` operator
```rs
if !matches!(value, Enum::Variant) {
    panic!("Do you think value matches Enum::Variant or not here, \
        if you didn't know Rust?");
}
```
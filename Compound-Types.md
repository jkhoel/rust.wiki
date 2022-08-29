> Compound types gather multiple values of other types into one type

## Tuple

-> Store multiple values of ANY type

```rust
let info: (u8, f64, i32) = (1, 3.3, 999);
```

Two ways of accessing members of a tuple:

```rust
let jets = info.0;
let fuel = info.1;
let ammo = info.2;

// - or -

let (jets, fuel, ammo) = info;
```

The last method being very reminiscent of deconstruction in ES6. Note that the values have no name and can only be referenced by indices.

> Please be aware that tuples currently have a maximum arity of 12 above which you can technically still use the tuple, but only with limited functionality. Arity means how many items are in the tuple, so the above tuple has an arity of 3

## Arrays

-> Stores multiple values of the SAME type

```rust
let buf = [1, 2, 3];  // Array of length 3, with the values passed
let buf = [0; 3];     // Array of length 3 with 0 as values => [0,0,0]

let buf: [u8; 3] = [1, 2, 3] // With type and length defined
```

Members are accessed by passing indices:

```rust
buf[0] // = 1
```

> Please be aware that arrays have a maximum size of 32. As with tuples, they can be larger but with limited functionality

Arrays live on the stack by default and are fixed size. So you will usually use Vectors or slices of Vectors instead of arrays

# IF-expressions

```rust
if num == 5 {
    "five"
} else if num == 4 {
    "four"
} else {
    "some other number"
};
```

- We do not need parentheses around the condition - EVERYTHING between `if` and `{` is the expression
- The condition __must__ evaluate to a boolean beacuse Rust does not like type coercion
- If is an **expression** - not a statement. Statements don't return values, but expressions do:

````rust
let msg = if num == 5 { "five"} else if num == 4 { "four"} else { "something else" };
````
- Note how the tail expression of all the conditions above return the same type!
- Note the semi-colon **after** the we have listed all the branch values and not inside them. This makes it so that branch value gets returned to `msg`. If we did not use the value of the expression, then this semi-colon could be omitted
- Rust does not have ternary if expressions, but instead we can make it into a sort of one-liner like shown above

The `return` statement only applies to function bodies, so putting a return here would return out of the current function



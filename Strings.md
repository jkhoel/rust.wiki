# Strings

Rust has no less than 6 _types of strings_ - but mostly we just care about two of them:

## str and String

`str` is called a `string slice` and mostly shows up like a _borrowed_ string slice `&str` and is often referred to as a string (really confusing...).

The data in a string slice cannot be modified. This is the biggest difference between `&str` and the `String` type.

We will often create a string by calling the `to_string()` method on a borrowed string slice, or by passing a borrowed string slice to `String::from`:

```rust

let msg = "ab🎉".to_string();

// or optionally, depending on the usage of msg later:<

let msg = String::from("ab🎉");

```

A borrowed string slice is internally made up of a `pointer` to some bytes, a `length` and a `capacity` that might be higher than what is currently being used:

<img src="./assets/str.png" title="borrowed string construction" width="350"/>

If we compare to how `Strings` are constructed:

<img src="./assets/string.png" title="String construction" width="350"/>


We can see that a borrowed string slice is a subset of a `String`. Which is why they share a bunch of other characteristics. Both borrowed strings and Strings are valid UTF-8 by definition, by compiler enforcement and by runtime checks


## Indexing strings

Strings cannot be indexed by character position. This is because characters are not exclusive to symbols we recognize from English for example, but rather Unicode needs to account for other languages, emojis etc.

In fact, characters have three "levels";
1. Bytes representing the scalar. These could be anywhere from 1 to 4 bytes long
2. Unicode Scalars. Sometimes only one Scalar is required, like with most of the English alphabet. But we also a type of Scalars called Diacritics that are modifiers we need in order to build the characters we want to show.
3. Unicode Graphemes would be the final symbol we want to show - combining one or more unicode scalars into a final product

So in short; this _might_ have worked;
```rust
// This might have worked, if this was how we indexed strings:
let word = "ABCD"

word[3] // D

// But this would not - as the Thai letters are Graphemes made up of several symbols:

let word = "สวัสดี"     // the Thai word sawatdee, meaning hello
word[3] // ??

``````
In fact, if we look at this breakdown of the word we see that word would probably return just the diacritic used to create the 2nd letter (or grapheme) of the word:

<img height="280" src="./assets/string-indexing.png" title="breakdown of a thai word"/>

> So in other words - we cannot guarantee that indexing into a string would actually return the grapheme we want unless we carefully examined each byte in the array

### How to index a string

When presented with a string, we have some options:
- Use the `word.bytes()` method to access the vector of UTF-8 bytes, and from there index into vector as bytes are fixed size. This would work fine for English text as long as you stick to the potion that overlaps ASCII.
- Use the `word.chars()` method to retrieve an `iterator` that you can use to iterate trough the unicode scalars
- Use a package like `unicode-segmentation` that provides handy function that return iterators that handle graphemes of various types

With each of these approaches, indexing into something will be a fast, constant-time operation. While if you iterate through something instead, it is going to process some variable number of bytes during each iteration of the loop.

Hopefully, you can sidestep most of these issues by using one of the many helper methods created to manipulate strings. But if you do end up manually using one of the iterators, then know that iterators have a handy method called `.nth()` that you can use in place of indexing:

```rust
word.iter().nth(3)      // Not sure if this would actually work, but we get the idea
```


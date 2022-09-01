Rust threading is portable. Meaning that the following code should work across Mac, Linux, Windows along with a bunch of other more esoteric platforms as well:

```rust
// Bring the thread module into scope
use std::thread;

fn main() {
    let handle = thread::spawn(move || {
        // Notice that thread::spawn() takes a closure without any arguments.

        // Do stuff in a child thread. Often, we would call a function here to keep things tidy

    });

    // ...do stuff simultaneously in the main thread

    // spawn() returns a join handle that will pause the thread we are on until the thread we
    // are joining has exited. In other words, here we wait until the thread has exited
    // before continuing/exiting the program:
    handle.join().unwrap();

    // Notice that the join() returns a Result enum. So that if we wanted to we could handle
    // panics, errors or success
}
```

Threading is great when you need to use CPU and memory concurrently, because they can run in
paralell on multiple cores. However, if we just want to continue doing some work while waiting
for something like disk or network I/O, then `async/await` is a better and more efficient approach.

## Channels

See example using channels [in the examples folder](../blob/main/excercises/ultimate-rust-crash-course/h_closures_threads/src/main.rs)

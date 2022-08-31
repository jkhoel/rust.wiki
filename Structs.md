In other languages you have classes - in Rust you have `Structs`:

```rust
struct RedFox {
    enemy: bool,
    life: u8,
    
    // In addition to data fields, a struct can also have methods and functions
}


// We could instantiate the struct like this

let fox = RedFox { enemy: true, life: 70, };

// ... but that the typical way of doing it would be to implement an associated 
// function to use as a constructor to create a struct with default values:

impl RedFox {
    // Add an associated function (think of it as a class method)
    fn new() -> Self {
        Self {
            enemy: true,
            life: 70,
        }
    }
    
    // ... any other methods or functions we want inside the implementation block goes here
    
    fn foo(self) {}

    fn borrow(&self) {}

    fn mut_borrow(&mut self) {}
}

// We then run this constructor method using the scope operator (::) to create an instance of RedFox
let fox = RedFox::new();

// Then, after instantiating the value, we can get/set fields and call methods with dot syntax similar to most languages

let life_left = fox.life;
fox.enemy = false;
fox.foo();
```

# Traits

In Rust there is no such thing as Class (or Struct) inheritance, like we might be used to from other languages. Instead
we Traits - similar to interfaces.

> Rust takes the composition over inheritance approach

Traits define required behaviour - In other words; functions and methods that a struct must implement if it wants to 
have that trait!

```rust
// Here we define the Noisy-trait. It speficies that the struct implementing 
// it *must* have a method named get_noise that returns a string slice:
trait Noisy {
    fn get_noise(&self) -> &str;
}

// Lets add an implementation of the Noisy trait for RedFox!
impl Noisy for RedFox {
    fn get_noise(&self) -> &str { "Meow?" }
}
```

One could ask, in the above examples - why not just implement the get_noise() method directly on the RedFox struct?

The answer is that once we have a trait, we can start writing generic function that accepts any value implementing certain traits!

```rust
// This function takes any item of type T, defined to be anything that implements the Noisy trait. Remember that a trait 
// defines *required* behaviour, so the function can use any behavior that the Noisy trait defines!
fn print_noise<T: Noisy>(item: T) {
    println!("{}", item.get_noise());
}
```

As long as one of either the trait or the struct is defined in your project - you can implement any trait for any struct:

```rust
impl Noisy for u8 {
    fn get_noise(&self) -> &str { "BYTE! "}
}

fn main() { 
    print_noise(5_u8); // prints "BYTE!"
} 
```

## Trait Inheritance

An interesting note on traits is that they DO implement inheritance, so a trait can inherit from another trait!

So lets say we had two trait inheritance hierarchies like shown below. Looking at the `Movement` hierarchy, we see that
both Ride and Fly implement the Run trait and by inheritance they also inherit Movement - but they do not implement 
each other. Same would go for `Explode` - It would inherit any required functions or methods defined in `Damage`:

```
Movement ──> Run ┬─> Ride
                 └─> Fly
                 
Damage ──> Explode 
```

So if we decided we wanted a `Horse` struct that implemented `Ride` and `Explode`, then it would also have to implement
`Movement`, `Run` and `Damage`. This could mean a lot of code just to get our Horse struct the way we want it, but
luckily we can define default trait behaviour inside our trait definition to help with this:

```rust
trait Run {
    fn run(&self) {
        println!("I am running!");
    }
}

struct Robot {}
impl Run for Robot {}

fn main() {
    let robot = Robot {};
    robot.run();
}

```
_The presence of an implementation will override the default. So we leave it blank in the example below in order to keep
the default behaviour_

> Note that you cannot define fields as part of traits (yet anyway). The workaround is to define setter and getter
> methods in your trait.

## A note on the Copy trait

Copy is a special trait in Rust. And if your type implements Copy, then it will be copied instead of moved in move 
situations. This makes sense for small values that fit entirely on the stack, which is why the simple primitive types 
like integers, floats and booleans implement Copy. However, if a type uses the heap at all then it cannot implement Copy.

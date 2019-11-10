# Rust

## Content
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Rust](#rust)
  - [Content](#content)
  - [Hello, World](#hello-world)
    - [Installation](#installation)
    - [Hello, World](#hello-world-1)
    - [Anatomy of a Rust Program](#anatomy-of-a-rust-program)
    - [Cargo](#cargo)
  - [Programming a Guessing Game](#programming-a-guessing-game)
    - [Anatomy of the Guessing Game](#anatomy-of-the-guessing-game)
    - [Generating a Secret Number](#generating-a-secret-number)
      - [Using a Create to Get More Functionality](#using-a-create-to-get-more-functionality)
      - [Ensuring Reproducible Builds with the *Cargo.lock* file](#ensuring-reproducible-builds-with-the-cargolock-file)
      - [Updating a Crate to Get a New Version](#updating-a-crate-to-get-a-new-version)
      - [View all APIs in a crate](#view-all-apis-in-a-crate)
      - [Generate the Secret Number](#generate-the-secret-number)
    - [Comparing the Guess to the Secret Number](#comparing-the-guess-to-the-secret-number)
  - [Common Programming Concepts](#common-programming-concepts)
    - [Variables and Mutability](#variables-and-mutability)
    - [Differeces Between Variables and Constants](#differeces-between-variables-and-constants)
    - [Shadowing](#shadowing)
    - [Data Types](#data-types)
      - [Scalar Type](#scalar-type)
        - [Inter Types](#inter-types)
        - [Floating-Point Types](#floating-point-types)
        - [The Boolean Type](#the-boolean-type)
        - [The Character Type](#the-character-type)
      - [Compound Types](#compound-types)
        - [Tuple Type](#tuple-type)
        - [The Array Type](#the-array-type)
    - [Functions](#functions)
      - [Function Parameters](#function-parameters)
      - [Function Returns](#function-returns)
    - [Control Flow](#control-flow)
      - [`if` Expressions](#if-expressions)
        - [`if` - `else if`](#if-else-if)
        - [`if` in a `let`](#if-in-a-let)
      - [Repetition with Loops](#repetition-with-loops)
        - [`loop`](#loop)
        - [`while`](#while)
        - [`for`](#for)
  - [Understanding Ownership](#understanding-ownership)
    - [What is Ownership](#what-is-ownership)
      - [Ownership Rules](#ownership-rules)
      - [Ways Variables and Data Interact: Move](#ways-variables-and-data-interact-move)
      - [Ways Variables and Data Interact: Clone](#ways-variables-and-data-interact-clone)
      - [Stack-Only Data: Copy](#stack-only-data-copy)
      - [Onwership and Funcitons](#onwership-and-funcitons)
      - [Return Values and Scope](#return-values-and-scope)
    - [References and Borrowing](#references-and-borrowing)
      - [Mutable References](#mutable-references)
      - [Dangling References](#dangling-references)
      - [The Rules of References](#the-rules-of-references)
    - [Slices](#slices)
      - [String Slice](#string-slice)
      - [String Literals Are Slices](#string-literals-are-slices)
      - [String Slices as Parameters](#string-slices-as-parameters)

<!-- /code_chunk_output -->

## Hello, World

### Installation

```bash
sudo pacman -S rustup
rustup default nightly
cargo install racer

echo "export CARGO_HOME=\"$HOME/.cargo\"" >> ~/.bashrc
echo "export RUSTBINPATH=\"$CARGO_HOME/bin\"" >> ~/.bashrc
echo "export RUST=\"$HOME/.rustup/toolchains/nightly-x86_64-unknown-linux-gnu\"" >> ~/.bashrc
echo "export RUST_SRC_PATH=\"$RUST/lib/rustlib/src/rust/src\"" >> ~/.bashrc
echo "export PATH=$PATH:$RUSTBINPATH" >> ~/.bashrc
source ~/.bashrc
```

### Hello, World

```bash
cargo new hello_world --bin
cd hello_world
cargo build
cargo run
```

- You will get a `main.rs` in `./hello_world/src`, codes in it are:

```rust
fn main() {
    println!("Hello, world!");
}
```

### Anatomy of a Rust Program

```rust
fn main() {

}
```

- These lines define a function in Rust.
- The `main` function is the entry of the whole program
- The `()` has the parameter tables in it
- The whole function body is enclosed in a pair of curly bracket `{}`
- `println!(...);`:
    - `println!` calls a macro while `println` calls a function. Using a `!` in rust means that a macro is called instead of a normal function
    - rust ends the line with a semicolon(`;`)

### Cargo

- Cargo is Rust's build system and package manager.
- In the `hello_world` directory, we've also got `Cargo.lock` and `Cargo.toml`
- `Cargo.toml`:

    ```TOML
    [package]
    name = "hello_world"
    version = "0.1.0"
    authors = ["********"]
    edition = "2018"

    # See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

    [dependencies]
    ```

    - This file is in the [TOML](https://github.com/toml-lang/toml) (Tom's Obvious, Minimal Language) format.
    - `[package]` section is the package configuring.
    - `[dependencies]` section is a section that used to list any of this project's dependencies. In Rust, packages of code are refferred to as *creates*.
- `cargo build`: build a binary in `./target/debug/`
- `cargo run`: run the binary built before
- `cargo check`: check the code but do not build, which is much faster than `cargo build`
- `cargo build --release`: instead build in `./target/debug` with debug symbols, this will build the target in `./target/release` with optimization and no symbols in.

## Programming a Guessing Game

``` Rust
use std::io;

fn main() {
    println!("Guess the number!");
    println!("Please input your guess.");

    let mut guess = String::new();
    io::stdin()
        .read_line(&mut guess)
        .expect("Failed to read line");
    println!("You guessed: {}", guess);
}
```

### Anatomy of the Guessing Game

- `use std::io;`: First bing the `io` library into scope, which comes from the standard library (aka `std`)
- `fn main() {` : the entry of the whole program
- The following two `println!` print the hints on the screen
- `let mut guess = String::new()`:
    - `let foo = bar;`: creates a new variable named *foo* and binds it to the value of *bar*. In Rust, variable are immutable by default. So `mut` is needed for vars that mutable.
    - `String::new()`: a function that returns a new instance of a `String` (a string type provided by the standard library that is a growable, UTF-8 encoded bit of text.)
    - `::`: calls an *associated function* (aka *static method*) of a type.
- `io::stdin().read_line(&mut guess).expect("Failed to read line");`:
    - `io::stdin()`: calls the `stdin` function from the `io` module. The `stdin` function returns an instance of `std::io::Stdin`, which is a type that represents a handle to the standard input for the terminal.
    - `.read_line(&mut guess)`: calls the `read_line` method on the standard input handle to get input from the user. We're also passing one argument to `read_line`: `&mut guess`. The argument `guess` needs to be mutable so the method can change its value.
    - `&`: indicates that this argument is a *reference*. **One of Rust’s major advantages is how safe and easy it is to use references.**
    - `.expect()`: `read_line` returns a value which is the type of `io::Result`. Rust has a number of types named Result in its standard library: a generic Result as well as speciﬁc versions for submodules, such as io::Result. The `Result` types are *enum*s, consists of `Ok` or `Err`. An instance of `io::Result` has an `except` method. If this instance of `io::Result` is an `Err` value, `except` will cause the program to crash and display the message that passed as an argument. If this instance of `io::Result` is an `Ok` value, expect will take the return value that `Ok` is holding and return just that value to you so you can use it.
    - `println!("You guessed: {}", guess);`: The `{}` are known as placeholders

### Generating a Secret Number

#### Using a Create to Get More Functionality

- A *create* is a collection of Rust source code files. The project we've built before is a *binary create*, which is an executable.
- The `rand` create is a *library create*, which contains code intended to be used in other programs.
- Before `rand` create is used, it should be declared as a dependency in Cargo.toml

```TOML
[dependencies]
rand = "0.3.14"
```

- Cargo understands [Semantic Versioning](https://semver.org/), which is a standard for writing version numbers. The number `0.3.14` is actually shorthand for `^0.3.14`, which means 'any version that has a public API compatible with version 0.3.14'
- Now that we have an external dependency, Cargo fetches the latest versions of everything from the *registry*, which is a copy of data from [Crates.io](https://crates.io/). Crates.io is where people in the Rust ecosystem post their open source Rust projects for others to use.
- After updating the registry, Cargo checks the `[dependencies]` section and downloads any crates you don’t have yet.

#### Ensuring Reproducible Builds with the *Cargo.lock* file

- When first run `cargo build`, Cargo figures out all the versions of the dependencies that fit the criteria and then writes them to the *Cargo.lock* file.

#### Updating a Crate to Get a New Version

- Cargo provides a command `cargo update`, which will ignore the *Cargo.lock* file and figure out all the latest versions that fits in *Cargo.toml*.
- Another *Cargo.lock* will be created if the update works.

#### View all APIs in a crate

- There's no need to remember which traits to use and which methods and functions to call from a crate.
- `cargo doc --opne` will help create a document that contains all APIs from the crates specified in *Cargo.toml*

#### Generate the Secret Number

```rust
use rand::Rng;
use std::io;

fn main() {
    println!("Guess the number!");

    let secret_num = rand::thread_rng().gen_range(1, 100);
    println!("The secret number is: {}", secret_num);

    println!("Please input your guess.");

    let mut guess = String::new();
    io::stdin()
        .read_line(&mut guess)
        .expect("Failed to read line");
    println!("You guessed: {}", guess);
}
```

- `rand::thread_rng()` returns a particular randon number generator that is local to the current thread of excution and seeded by the OS.
- `gen_range(start, end)` returns a random integer that in [start, end).

### Comparing the Guess to the Secret Number

```rust
use rand::Rng;
use std::cmp::Ordering;
use std::io;

fn main() {
    println!("Guess the number!");

    let secret_num = rand::thread_rng().gen_range(1, 100);

    loop {
        println!("Please input your guess.");

        let mut guess = String::new();
        io::stdin()
            .read_line(&mut guess)
            .expect("Failed to read line");
        let guess: u32 = match guess.trim().parse() {
            Ok(num) => num,
            Err(_) => {
                println!("Input a number please.");
                continue;
            }
        };
        println!("You guessed: {}", guess);
        match guess.cmp(&secret_num) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big"),
            Ordering::Equal => {
                println!("You win");
                break;
            }
        }
    }
}

```

- A `match` expression is made up of *arms*. An *arm* consists of a *pattern* and the code that should be run if the value given to the beginning of the `match` expression fits that arm's pattern.
- Number in Rust defaults to an `i32`, which is also the type of `secret_num`. So we should parse the variable `guess` from String to integer (`i32`, `u32`, `i64`, `u64`, etc.) first.
- Rust allows us to *shadow* the previous value of guess with a new one. This feature is used in situations in which a value should be converted from one type to another type.
- In this case, we convert the variable `guess` from String to integer without create another unique variables.
- The colon(`:`) after `guess` tells Rust the variable's type.
- If the `parse` is not able to turn the string into a number, it will return an `Err` value that contains mor information about the error, which will match the pattern `Err(_)`.
    - The underscore, `_`, is a catchall value.

## Common Programming Concepts

### Variables and Mutability

- In Rust, the compiler guarantees that when you state that a value won’t change, it really won’t change.
- Variables are immutable only by default; `mut` can be annotated to allow this variable to be changed.

### Differeces Between Variables and Constants

- Being unable to change the value of a variable is similiar to another concept that known as *constants*. But there are a few differences between constants and variables.
- First, a constant cannot be annotated with `mnt`, it is always immutable.
- A constant is declared with keyword `const` instead of `let`, and the type of the value **must** be annotated.
- Constants can be declared in any scope, including the global scope.
- Constants may be set only to a constant expression, not the result of a function call or any other value that could only be computed at runtime.

### Shadowing

- As is shown in [Comparing the Guess to the Secret Number](#comparing-the-guess-to-the-secret-number), a new variable can be declared with the same name as a previous variable, and the tnew one shadows the previous one.
- Shadowing is different from marking a variable as `mut`, because a compile-time error will occurs if we accidentally try to reassign to this variable without using `let` keyword.
- The other difference between `mut` and shadowing is that a brand new variable is created when `let` is used and the type of the variable can be changed.

### Data Types

#### Scalar Type

- A *scalar* type represents a single value

- Rust has for primary scalar types: integers, floating-point numbers, Booleans, and characters.

##### Inter Types

<table>
  <caption>Integer Types in Rust</caption>
  <tr>
    <th>Length</th>
    <th>Signed</th>
    <th>Unsigned</th>
  </tr>
  <tr>
    <td>8-bit</td>
    <td>i8</td>
    <td>u8</td>
  </tr>
  <tr>
    <td>16-bit</td>
    <td>i16</td>
    <td>u16</td>
  </tr>
  <tr>
    <td>32-bit</td>
    <td>i32</td>
    <td>u32</td>
  </tr>
  <tr>
    <td>64-bit</td>
    <td>i64</td>
    <td>u64</td>
  </tr>
  <tr>
    <td>128-bit</td>
    <td>i128</td>
    <td>u128</td>
  </tr>
  <tr>
    <td>arch (32 for 32-bits OS, and 64 for 64-bits OS)</td>
    <td>isize</td>
    <td>usize</td>
  </tr>
</table>

<table>
  <caption>Integer Literals in Rust</caption>
  <tr>
    <th>Number literals</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>Decimal</td>
    <td>98_222</td>
  </tr>
  <tr>
    <td>Hex</td>
    <td>0xff</td>
  </tr>
  <tr>
    <td>Octal</td>
    <td>0o77</td>
  </tr>
  <tr>
    <td>Binary</td>
    <td>0b1111_0000</td>
  </tr>
  <tr>
    <td>Byte</td>
    <td>b'A'</td>
  </tr>
</table>

##### Floating-Point Types

<table>
  <caption>Floating-Point Types in Rust</caption>
  <tr>
    <th>Length</th>
    <th>Types</th>
  </tr>
  <tr>
    <td>32-bit(float)</td>
    <td>f32</td>
  </tr>
  <tr>
    <td>64-bit(double)</td>
    <td>f64</td>
  </tr>

</table>

##### The Boolean Type

- a Boolean type in Rust has two possible values: `true` and `flase`. 

- Booleans are one byte in size. Specified using `bool`

##### The Character Type

- Rust's `char` type is the language's most primitive alphabetic type.
- `char` literals are specified with single quotes, as opposed to string literals, which use double.
- Rust's `char` type is **four** bytes in size, representing a Unicode Scalar Value.

#### Compound Types

- *Compound types* can group multiple values into one type.
- Rust has two primitive compound types: tuples and arrays.

##### Tuple Type

- A `tuple` has fixed length: once declared, it cannot grow or shrink in size.
- A tuple is created like following: `let tup: (i32, f64, u8) = (600, 1.1, 243);`
- Pattern matching is used to destructure a tuple value, like following: `let (x, y, z) = tup; // x = 600, y = 1.1, z = 243`
- Access to tuple elements needs a period `.`, like following:`let x1 = tup.0; // x1 = 600`

##### The Array Type

- Every element of an array must have the same type.
- Arrays in Rust have a fixed length, like tuples
- An array is created like following:

```Rust
let a = [1, 2, 3, 4, 5];
let b = ["12", "34", "56"];
let c: [i32, 5] = [1, 2, 3, 4, 5];
let d = [3; 5]; // [3, 3, 3, 3, 3]
```

- Acess to array elements needs a bracket `[]`, like following: `let first = a[0];`
- A variable in the bracket is also allowed: `let one_element = a[index]`

### Functions

- Rust defines a function with keyword `fn`

```Rust
fn main() {
    println!("Hello, world!");
}
```

#### Function Parameters

- Functions can take parameters, which should be specified its type while defining.

```Rust
fn foo(x: i32) {
    println!("x is {}", x);
}
```

#### Function Returns

- The return value is declared after an arrow(`->`)

- A `return` can be used anywhere in a function to return the value.

- But most functions return the last expression implicitly.

```Rust
fn five() -> i32 {
    5
}

fn six() -> i32 {
    return 6;
}
```

- Especially, if the last line of the function is a statement rather than expression, an empty tupe will be returned.

```Rust

fn foo() -> i32 {
    6;
}

error[E0308]: mismatched types
 --> src/main.rs:5:13
  |
5 | fn foo() -> i32 {
  |    ---      ^^^ expected i32, found ()
  |    |
  |    implicitly returns `()` as its body has no tail or `return` expression
6 |     6;
  |      - help: consider removing this semicolon
  |
  = note: expected type `i32`
             found type `()`
```

### Control Flow

#### `if` Expressions

```Rust
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

- Blocks of code associated with the conditions in `if` expressions are sometimes called `arm`s, just like the arms in `match` expressions.

- The condition in `if` expressions **must** be a `bool`.

##### `if` - `else if`

- Just like the other programming language

##### `if` in a `let`

```Rust
fn main() {
    let condition = true;
    let number = if condition {
        5
    } else {
        6
    };

    println!("The value of number is: {}", number);
}
```

- Like the ternary expression `?:` in C/CPP

- the two operands must be in the same type

#### Repetition with Loops

- Rust has three kinds of loops: `loop`, `while`, `for`

##### `loop`

- The `loop` keyword just goes into an infinite loop to execute a block until a `break`

- The `break` keyword can return values from a loop

```Rust
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;

        if counter == 10 {
            break counter * 2;
        }
    };

    println!("The result is {}", result);
}
```

##### `while`

```Rust
fn main() {
    let mut number = 3;

    while number != 0 {
        println!("{}!", number);

        number -= 1;
    }

    println!("LIFTOFF!!!");
}
```

##### `for`

```Rust
fn main() {
    let a = [10, 20, 30, 40, 50];

    for element in a.iter() {
        println!("the value is: {}", element);
    }
}

fn main() {
    for number in (1..4).rev() {
        println!("{}!", number);
    }
    println!("LIFTOFF!!!");
}
```

## Understanding Ownership

- Ownership enables Rust to make memory safety guarantees without needing a garbage collecto (aka GC).

### What is Ownership

- Memory is managed through a system of ownership with a set of rules that the compiler checks at compile time. It won't slow down the program.

#### Ownership Rules

- Each value in Rust has a variable that’s called its owner.
- There can only be one owner at a time.
- When the owner goes out of scope, the value will be dropped.

#### Ways Variables and Data Interact: Move

```Rust
let s1 = String::from("hello");
let s2 = s1;
```

- To ensure memory safety, there’s one more detail to what happens in this situation in Rust. Instead of trying to copy the allocated memory, Rust considers `s1` to no longer be valid and, therefore, Rust doesn’t need to free anything when `s1` goes out of scope. Check out what happens when you try to use `s1` after `s2` is created; it won’t work:

```Rust
println!("{}, world!", s1);



error[E0382]: use of moved value: `s1`
 --> src/main.rs:5:28
  |
3 |     let s2 = s1;
  |         -- value moved here
4 |
5 |     println!("{}, world!", s1);
  |                            ^^ value used here after move
  |
  = note: move occurs because `s1` has type `std::string::String`, which does
  not implement the `Copy` trait
```

#### Ways Variables and Data Interact: Clone

- Simply like the deep clone.

```Rust
let s1 = String::from("hello");
let s2 = s1.clone();

println!("s1 = {}, s2 = {}", s1, s2);
```

#### Stack-Only Data: Copy

- Rust has a special annotation called the `Copy` trait that we can place on types like integers that are stored on the stack. If a type has the `Copy` trait, an older variable is still usable after assignment. Rust won’t let us annotate a type with the `Copy` trait if the type, or any of its parts, has implemented the `Drop` trait. If the type needs something special to happen when the value goes out of scope and we add the `Copy` annotation to that type, we’ll get a compile-time error.

- Types with `Copy` trait: simply think all groups of simple scalar values can be `Copy`
    - All the integer types, such as u32.
    - The Boolean type, bool, with values true and false.
    - All the floating point types, such as f64.
    - The character type, char.
    - Tuples, if they only contain types that are also Copy. For example, (i32, i32) is Copy, but (i32, String) is not.

#### Onwership and Funcitons

- Passing a variable to a function will move or copy, just as assignment does.

```Rust
fn main() {
    let s = String::from("hello");  // s comes into scope

    takes_ownership(s);             // s's value moves into the function...
                                    // ... and so is no longer valid here

    let x = 5;                      // x comes into scope

    makes_copy(x);                  // x would move into the function,
                                    // but i32 is Copy, so it’s okay to still
                                    // use x afterward

} // Here, x goes out of scope, then s. But because s's value was moved, nothing
  // special happens.

fn takes_ownership(some_string: String) { // some_string comes into scope
    println!("{}", some_string);
} // Here, some_string goes out of scope and `drop` is called. The backing
  // memory is freed.

fn makes_copy(some_integer: i32) { // some_integer comes into scope
    println!("{}", some_integer);
} // Here, some_integer goes out of scope. Nothing special happens.
```

- Here `s` cannot be use after takes_ownership is called

#### Return Values and Scope

- Return values can also transfer ownership.

```Rust
fn main() {
    let s1 = gives_ownership();         // gives_ownership moves its return
                                        // value into s1

    let s2 = String::from("hello");     // s2 comes into scope

    let s3 = takes_and_gives_back(s2);  // s2 is moved into
                                        // takes_and_gives_back, which also
                                        // moves its return value into s3
} // Here, s3 goes out of scope and is dropped. s2 goes out of scope but was
  // moved, so nothing happens. s1 goes out of scope and is dropped.

fn gives_ownership() -> String {             // gives_ownership will move its
                                             // return value into the function
                                             // that calls it

    let some_string = String::from("hello"); // some_string comes into scope

    some_string                              // some_string is returned and
                                             // moves out to the calling
                                             // function
}

// takes_and_gives_back will take a String and return one
fn takes_and_gives_back(a_string: String) -> String { // a_string comes into
                                                      // scope

    a_string  // a_string is returned and moves out to the calling function
}
```

- Taking ownership and then returning ownership with every function is a bit tedious. In this case, references are using.

### References and Borrowing

```Rust
fn main() {
    let s1 = String::from("hello");

    let len = calculate_length(&s1);

    println!("The length of '{}' is {}.", s1, len);
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

- `&s1` is passed into `calculate_length` and, in its definition, `&String` is taken rather than `String`

- These ampersands are *references*, which allow some one to refer to some value without taking ownership of it.

- We don’t drop what the reference points to when it goes out of scope because we don’t have ownership.

- If we want to change the value of reference, `&mut` must be declared

#### Mutable References

```Rust
fn main() {
    let mut s = String::from("hello");

    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

- This way, the reference to s has be `mut`, so it can be changed in the function `change`

- But you can have **only one** mutable reference to a particular piece of data in a particular scope. This code will fail:

- These codes will fail:

```Rust
let mut s = String::from("hello");

let r1 = &mut s;
let r2 = &mut s;

println!("{}, {}", r1, r2);

error[E0499]: cannot borrow `s` as mutable more than once at a time
 --> src/main.rs:5:14
  |
4 |     let r1 = &mut s;
  |              ------ first mutable borrow occurs here
5 |     let r2 = &mut s;
  |              ^^^^^^ second mutable borrow occurs here
6 |
7 |     println!("{}, {}", r1, r2);
  |                        -- first borrow later used here
```

- This restriction has earned Rust the benefit of preventing data races at compile time.

- A similar rule exists for combining mutable and immutable references. We also cannot have a mutable reference while we have an immutable one.

``` Rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
let r3 = &mut s; // BIG PROBLEM

println!("{}, {}, and {}", r1, r2, r3);



error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:6:14
  |
4 |     let r1 = &s; // no problem
  |              -- immutable borrow occurs here
5 |     let r2 = &s; // no problem
6 |     let r3 = &mut s; // BIG PROBLEM
  |              ^^^^^^ mutable borrow occurs here
7 |
8 |     println!("{}, {}, and {}", r1, r2, r3);
  |                                -- immutable borrow later used here
```

- But these codes do work, because a reference's scope starts from where it is introduced and continues through the last time that is used.

```Rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
println!("{} and {}", r1, r2);
// r1 and r2 are no longer used after this point

let r3 = &mut s; // no problem
println!("{}", r3);
```

#### Dangling References

- There's no danging pointer in Rust!

```Rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String { // dangle returns a reference to a String

    let s = String::from("hello"); // s is a new String

    &s // we return a reference to the String, s
} // Here, s goes out of scope, and is dropped. Its memory goes away.
  // Danger!
```

#### The Rules of References

1. At any given time, you can have either one mutable reference or any number of immutable references.
1. References must always be valid.

### Slices

- Another data type that does not have ownership is the *slice*.

- Slices let you reference a contiguous sequence of elements in a collection rather than the whole collection.

#### String Slice

- The type that signifies "string slice" is write as `&str`

```Rust
fn main() {
let s = String::from("hello world");

let hello = &s[0..5];
let hello1 = &s[..5];
let world = &s[6..11];
let world1 = &s[6..];
let hello_world = &s[..];
let 1st_world = first_world(&s);
}


fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

- Also It's impossible to keep the slice of a string while clearing the string itself.

```Rust
fn main() {
    let mut s = String::from("hello world");

    let word = first_word(&s);

    s.clear(); // error!
    // clear is declared as :
    // fn clear(&mut self) {
    //     self.vec.clear()
    // }

    println!("the first word is: {}", word);
}


error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
  --> src/main.rs:18:5
   |
16 |     let word = first_word(&s);
   |                           -- immutable borrow occurs here
17 |
18 |     s.clear(); // error!
   |     ^^^^^^^^^ mutable borrow occurs here
19 |
20 |     println!("the first word is: {}", word);
   |                                       ---- immutable borrow later used here

```

#### String Literals Are Slices

- String literals being stored inside the binary, rather than alloced in the heap.

- The type of string literals are [`&str`](#string-slice). It also explains why the string literals cannot be modified

#### String Slices as Parameters

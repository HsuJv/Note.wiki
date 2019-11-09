# Rust

## Content
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Rust](#rust)
  - [Content](#content)
  - [Installation](#installation)
  - [Hello, World](#hello-world)
    - [Anatomy of a Rust Program](#anatomy-of-a-rust-program)
    - [Cargo](#cargo)
  - [Programming a Guessing Game](#programming-a-guessing-game)
    - [Anatomy of the Guessing Game](#anatomy-of-the-guessing-game)
    - [Generating a Secret Number](#generating-a-secret-number)
      - [Using a Create to Get More Functionality](#using-a-create-to-get-more-functionality)
      - [Ensuring Reproducible Builds with the *Cargo.lock* file](#ensuring-reproducible-builds-with-the-cargolock-file)

<!-- /code_chunk_output -->

## Installation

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

## Hello, World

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

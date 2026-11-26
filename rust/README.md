# Rust notes

Short, practical notes collected while studying and testing.

## Check without building

```rust
cargo check
```

## Run clippy as errors

```rust
cargo clippy -- -D warnings
```

## Option combinators

```rust
let len = name.as_deref().map(str::len).unwrap_or(0);
```

## Result with ? operator

```rust
fn read() -> std::io::Result<String> {
    std::fs::read_to_string("cfg.toml")
}
```

## Derive common traits

```rust
#[derive(Debug, Clone, PartialEq)]
struct Config { port: u16 }
```

## Iterators instead of loops

```rust
let total: i32 = v.iter().filter(|x| **x > 0).sum();
```

## Cargo workspace

```toml
[workspace]
members = ["core", "cli"]
```

## Simple error with thiserror

```rust
#[derive(thiserror::Error, Debug)]
enum AppError {
    #[error("not found: {0}")]
    NotFound(String),
}
```

## Match on enum

```rust
match cmd {
    Cmd::Start => start(),
    Cmd::Stop => stop(),
}
```

## Build release binary

```rust
cargo build --release
```

## Run tests with output

```rust
cargo test -- --nocapture
```

## Ownership: borrow instead of move

```rust
fn len(s: &String) -> usize { s.len() }
```

## Vec and HashMap

```rust
use std::collections::HashMap;
let mut m: HashMap<&str, i32> = HashMap::new();
*m.entry("a").or_insert(0) += 1;
```

## Read CLI args with clap

```rust
#[derive(clap::Parser)]
struct Args {
    #[arg(short, long)]
    name: String,
}
```

## Format and doc

```rust
cargo fmt && cargo doc --open
```

## Lifetimes basics

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}
```

## Traits

```rust
trait Greet { fn hello(&self) -> String; }
```

## Add a dependency

```bash
cargo add serde --features derive
```

## Anyhow for app errors

```rust
fn main() -> anyhow::Result<()> {
    let cfg = std::fs::read_to_string("cfg.toml")?;
    Ok(())
}
```

## Struct impl block

```rust
struct Counter { n: u32 }
impl Counter {
    fn inc(&mut self) { self.n += 1; }
}
```

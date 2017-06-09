# Add dependency

Like most open source Rust packages, Pinto is available on [Crates.io](https://crates.io). Add [`pinto`](https://crates.io/crates/pinto) as a dependency in your Rust project's `Cargo.toml` file:

```toml
[dependencies]
pinto = "0.4"
```

The next time you build your project with `cargo`, Pinto will be downloaded and ready for use.

# Include Pinto

In your source code, include the Pinto crate and bring in its primary module:

```rust
extern crate pinto;
use pinto::query_builder;
```

# Use Pinto

Pinto provides easy-to-use functions the primary SQL statements: `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. Here's a complete example that prints a simple `SELECT` query:

```rust
extern crate pinto;
use pinto::query_builder;

fn main() {
    let query = query_builder::select("users")
        .fields(&["id", "name"])
        .filter("name = $1")
        .order_by("id", query_builder::Order::Asc)
        .build();

    println!("{}", query);
}
```

Ready for more? Explore the [API documentation](https://docs.rs/pinto).
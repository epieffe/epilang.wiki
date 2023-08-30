## Quick examples
Here are some quick Epilang program examples to get familiar with the basic language concepts.

Let's write a program that computes the [factorial](https://en.wikipedia.org/wiki/Factorial) of a number `n`:

```rust
let n = 5;
fn factorial(n) {
  let result = 1;
  while n > 0 {
    result = result * n;
    n = n - 1;
  }
  result
};
// evaluates to 120
factorial(n)
```

This is a recursive implementation of the `factorial` function above:
```rust
fn factorial(n) {
  if n <= 0 { 1 }
  else { n * factorial(n - 1) }
};
```
Here are some quick Epilang program examples to get familiar with the basic language concepts.

## Hello World
This is the most simple program you can write in Epilang. It just prints a greeting message and exits.
```rust
println("Hello World!")
```
Maybe we would like to ask users to input their name in order to print a custom hello message:
```rust
let name = input("Insert your name: ");
println("Hello " + name)
```

## Factorial
This program recursively computes the [factorial](https://en.wikipedia.org/wiki/Factorial) of 5 and prints the result:
```rust
fn factorial(n) {
  if n <= 0 { 1 }
  else { n * factorial(n - 1) }
};
let n = 5;
println(factorial(n))
```
This is an equivalent implementation of the `factorial` function above that computes the result iteratively:
```rust
fn factorial(n) {
  let result = 1;
  while n > 0 {
    result = result * n;
    n = n - 1;
  };
  result
}
```
This chapter explains how some of the most common programming constructs work in Epilang. None of these concepts are unique to Epilang, the syntax of Epilang is mostly borrowed from [Rust](https://www.rust-lang.org), while the memory management is greatly inspired from [Java](https://www.oracle.com/java).

## Variables
Variables can be declared using the `let` keyword, with an optional initial value:
```rust
let x = 3
```
or we can declare the variable with no initial value and assign it later:
```rust
let x;
/* other stuff */
x = 3
```

## Blocks
A variable is only accessible in its scope. We can use blocks to create scopes:
```rust
let x = 3;
let y = {
  // previous x declaration is
  // shadowed by the new one
  let x = 4;
  x
};
println(x); // Prints 3
println(y) // Prints 4
```

## Numbers
Value size of types `Int` and `Float` depends by the system architecture. This means that `Int` values can handle 2^32 values on 32-bit systems and 2^64 values on 64-bit systems.
```rust
let int = 3; // Variable with Int type
let float = 3.5 // Variable with Float type
```

## Strings
Strings are immutable
```rust
let s1 = "Hello ";
let s2 = "World!";
// Create a new String concatenating s1 and s2
let message = s1 + s2;
```

## List
`List` is a built-in data type in Epilang.
```rust
let l1 = [1, 2, 3, 4];
// Append 5 on top of l1
l1.push(5);
// Remove and return value on top of l1
let last_value = l1.pop();
// retrieve number on elements in l1
let length = l1.len();
let l2 = [5, 6];
// Create a new List concatenating l1 and l2
let concat = l1 + l2
```




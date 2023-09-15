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

## Function declarations
Declaring a function is a shortcut for creating a `Function` value and assigning it to a variable. Functions can be called recursively.
```rust
/// Computes the product of all
/// positive integers from 1 to n
fn factorial_iterative(n) {
  let result = 1;
  while n > 0 {
    result = result * n;
    n = n - 1;
  };
  // no need to use `return`
  result
};

/// Same as above but using recursion
fn factorial_recursive(n) {
  if n <= 0 { 1 }
  else { n * factorial_recursive(n - 1) }
};

let result_iterative = factorial_iterative(5);
let result_recursive = factorial_recursive(5);
```

## Anonymous functions
Functions can be created with no name and not necessarily assigned to a variable.
```rust
// Assign anonymous function to a variable
let sum = |x, y| { x + y };
// But maybe not. Just print 7
println(|x| { x + 1 }(sum(5 + 1)))
```

## Classes
Classes behaviour in Epilang is mostly inspired by Java, while the syntax is quite different. Only one constructor is allowed.
```rust
class MyClass {
  let field1
  let field2
  
  // Optional constructor
  fn self(field1, field2) {
    self.field1 = field1;
    self.field2 = field2;
  }
  
  fn set_field1(field1) {
    self.field1 = field1
  }

  fn get_field1() {
    self.field1
  }

  /* Other methods ... */
};

let object = MyClass(1, 2);
let f = object.get_field1();
```




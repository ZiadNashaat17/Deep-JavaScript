# Data Types
`typeof undefined => 'undefined'`

`typeof null => 'object'`

# let, const, var
`let` and `const` are block scoped, and `var` is function scoped. 
You should never use `var`, always use `let` instead.

Not declaring variable at all will also work, like this: 
```
name = 'ziad';
console.log(name); // ziad
```
but this is a terrible idea, because this does't create the variable in the current scope instead JS will create a property on the global object.

# Basic Operators
`2 ** 3` means 2 to the power of 3.

We can use `+` to concatenate strings.

```
let x = 10;
x += 5;
console.log(x); // 15 => x = x + 5;

x *= 4;
console.log(x); // 60 => x = x * 4;

x++; 61 => x = x + 1;
x--; 60 => x = x - 1;
```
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
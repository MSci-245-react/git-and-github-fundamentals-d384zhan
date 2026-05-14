# Why JavaScript

JavaScript runs in the browser, runs on the server via Node, and is the foundation for React. For our MSE245 course, it lets us work across the whole stack via React on the frontend, Express on the server, and MySQL as the database.

```javascript
typeof null
0.1 + 0.2
[] + []
[] + {}
[1, 2, 3] + [4, 5, 6]
"5" - 1
"5" + 1
NaN === NaN
```

```
'object'
0.30000000000000004
''
'[object Object]'
'1,2,34,5,6'
4
'51'
false
```

Key takeaways:

- `typeof null` returns `'object'`, a known bug preserved for backward compatibility
- Floating-point math is imprecise so we prefer integer cents or a library like `decimal.js` for those calculations
- The `+` operator coerces to string when either operand is a string and `-` always coerces to number
- Use `Number.isNaN(x)` to check for `NaN` since `NaN === NaN` is `false`
- Prefer `const` by default, `let` when reassignment is needed, and avoid `var`

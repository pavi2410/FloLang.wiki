```
let x = read()

fun factorial (n) {
  if n == 0 { return 1 }
  return n * factorial(n - 1)
}

let f = factorial(x)

write("{x}! = {f}")
```

Maybe Python with braces???

```
x = int(input())

def factorial(n) {
  if n == 0 { return 1 }
  return n * factorial(n - 1)
}

f = factorial(x)

print("{x}! = {f}")
```
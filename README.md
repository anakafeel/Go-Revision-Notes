# 🐹 Go Revision Notes

A concise summary of Go basics from [The Go Tour](https://go.dev/tour), made for quick revision and reference.  
Includes syntax reminders, examples, and key differences from languages like Python or C.

---

## 1. Introduction

Go is a statically typed, compiled language designed at Google.  
It emphasizes **simplicity**, **concurrency**, and **fast compilation**.

### Key Features
- Static typing (like C/C++)  
- Garbage collection  
- Built-in concurrency via goroutines  
- Easy cross-compilation  
- Formatting enforced by `go fmt`

---

## 2. Basics

### Hello, World
```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, Go!")
}

```
### Variables and Types
```
var x int = 10
var name string = "Saim"
```
### Type inference can also be used 
```
var y = 20           // Go infers int
name := "Hashmi"     // Short declaration (only inside functions)
```
### Decleration:

```go
x int = 5 //GO
```
```C/Python
int x = 5 / x = 5 //C&Python
```
| Type                                     | Description     |
| ---------------------------------------- | --------------- |
| `bool`                                   | true / false    |
| `string`                                 | UTF-8 text      |
| `int`, `int8`, `int16`, `int32`, `int64` | integers        |
| `uint` etc.                              | unsigned ints   |
| `float32`, `float64`                     | floating points |
| `complex64`, `complex128`                | complex numbers |

### Example
```
var a, b int = 3, 4
var f float64 = math.Sqrt(float64(a*a + b*b))
```
```
const Pi = 3.14
const Truth = true
```
Constants cannot be declared using `=`.




---

## 3. Control Structures
### If/Else
```go
if x > 10 {
	fmt.Println("Big")
} else {
	fmt.Println("Small")
}
```
✅ No parentheses needed.
✅ Curly braces must be used.

### For Loops
```go
for i := 0; i < 5; i++ {
	fmt.Println(i)
}
```
Go has only one loop keyword `for`.

But , it can mimic `while` :
```go
for x < 10 {
	x++
}
```
Or infinite loop: 
```go
for {
	// break manually
}
```
### Switch
```go
switch day := "Sunday"; day {
case "Saturday", "Sunday":
	fmt.Println("Weekend")
default:
	fmt.Println("Weekday")
}
```
✅ No `break` needed — Go breaks automatically.

---
### Summary Cheatsheet
| Concept   | Go Syntax                    | Example                 |
| --------- | ---------------------------- | ----------------------- |
| Variable  | `var x int = 5`              | `var msg string = "hi"` |
| Short var | `:=`                         | `x := 5`                |
| Function  | `func add(a int, b int) int` | `return a + b`          |
| Pointer   | `*int`, `&x`                 |                         |
| Array     | `[5]int`                     |                         |
| Slice     | `[]int`                      | `append(nums, 3)`       |
| Map       | `map[string]int`             |                         |
| Struct    | `type Person struct {...}`   |                         |
| Interface | `type Shape interface {...}` |                         |
| Goroutine | `go func() {...}()`          |                         |

### Tips
- Always run `go fmt` to auto-format code.
- Use `go run file.go` to execute quickly.
- `go doc fmt.Println` shows docs for a function.
- `:=` only works inside functions.
- Exported names (visible outside package) start with `capital letters`.

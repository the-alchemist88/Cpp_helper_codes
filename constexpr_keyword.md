# constexpr keyword

`constexpr` ensures that a variable can only be initialized with a constant expression; otherwise the program is ill-formed and the compiler reports an error. A constant expression is an expression that the compiler can evaluate at compile time and that produces a constant value according to the C++ rules.

Can `x` be used where the code requires a constant expression, for example as a case label or for indicating array size?

In C language the answer is no. In C++ it depends on whether `x` is a `const` variable of **integral or enumeration type** initialized by a constant expression. If so, then yes.

Ex:
```cpp
int foo();

int main()
{
	const int x = 5;
	const int y = foo();
	int z = x + 4;

	int a[x]; // ok
	int b[y]; // error, y is not a constant expression (*)
	int c[z]; // error, z is not a constant expression (*)
}
```
(*) GCC and Clang accept variable length arrays as an extension, so they do not report an error by default. Use `-pedantic-errors` to get the standard-conforming error.

This rule for `const` does **not** cover other types such as floating point. This is where `constexpr` differs from `const`:

```cpp
const int i = 5;
const double d = 1.5;
constexpr double cd = 1.5;

static_assert(i == 5);    // ok
static_assert(d == 1.5);  // error, d is not usable in constant expressions
static_assert(cd == 1.5); // ok
```

## Which expressions are evaluated as a constant expression?

General rule: an expression is a constant expression if, during its evaluation, nothing depends on a runtime value, no non-`constexpr` function is called, and no undefined behavior occurs.

- Literals

  ```cpp
  5
  3.14
  true
  'A'
  ```

- Expressions formed from literals and other constant expressions (arithmetic, comparison, logical, conditional)

  ```cpp
  5 + 3
  10 * 2
  20 / 5
  10 > 5 && 3 < 7
  true ? 10 : 20
  ```

- Values of `constexpr` variables

  ```cpp
  constexpr int x = 10;
  constexpr int y = x + 5;
  ```

- Calls to `constexpr` functions, when the call can be evaluated at compile time

  ```cpp
  constexpr int square(int x) {
      return x * x;
  }

  constexpr int x = square(5);
  ```

- Compile-time operations such as `sizeof`

  ```cpp
  sizeof(int)
  ```

- Appropriate uses of `constexpr` objects

  ```cpp
  constexpr std::array<int, 3> a{1, 2, 3};
  constexpr int x = a[0];
  ```

## Which expressions are not evaluated as a constant expression?

Expressions that depend on *runtime values* cannot be constant expressions.

- Non-const variables

  ```cpp
  int n = 10;

  constexpr int x = n;  // Not a constant expression
  ```

  The fact that `n` currently contains `10` is not enough. `n` is a non-const variable and can change at runtime.

- Expressions involving non-const variables

  ```cpp
  int x = 10;

  x + 5;  // Not a constant expression
  ```

  But if `x` is a `constexpr` variable:

  ```cpp
  constexpr int x = 10;

  x + 5;  // Constant expression
  ```

- Expressions whose evaluation has undefined behavior

  ```cpp
  constexpr int a = 1 / 0;                    // error, division by zero
  constexpr int b = std::numeric_limits<int>::max() + 1; // error, overflow
  ```

## constexpr Variables

- A `constexpr` variable can only be initialized by constant expressions.

```cpp
constexpr int x = 10; // x's type is const int
```
Ex:
```cpp
#include <iostream>
#include <type_traits>

using namespace std;

int main()
{
	int i{};
	const int ci{};
	constexpr int cxi = 5;

	std::cout << boolalpha << is_same_v<decltype(i), decltype(ci)> << '\n';
	std::cout << boolalpha << is_same_v<decltype(ci), decltype(cxi)> << '\n';
}
```
<ins>Output</ins>  
false  
true

- Aggregate types can also be constexpr:
```cpp
constexpr int arr[] = {1,3,5,7,9};
constexpr int x = arr[1] + arr[3] + 6;
```

- A `constexpr` variable is always `const`, and it is also implicitly `inline` when it qualifies a static data member (inline variables were added by C++17).
Please note that there is **no** type such as *constexpr T*, it denotes *const T*.

Ex1:
```cpp
constexpr int x = 10; // type of x is const int
x = 5; // error
```
Ex2:
```cpp
int g = 7;
int main()
{
	constexpr int* p1 = &g; // p1 is int* const: the pointer is const, the pointee is not

	*p1 = 10; // ok
	p1 = nullptr; // error

	constexpr const int* p2 = &g; // p2 is const int* const: both the pointer and the pointee are const
	*p2 = 20; // error
}
```
`&g` is a constant expression because `g` has static storage duration, so its address is fixed. Taking the address of a local (automatic) variable, as in `constexpr int* p = &local;`, does not compile.

### Linkage and inline at namespace scope

At namespace scope, a `constexpr` variable is implicitly `const` and therefore has **internal linkage**; it is **not** implicitly `inline`. Every translation unit gets its own copy. Use `inline constexpr` (C++17) to get a single object with external linkage across translation units.

```cpp
constexpr int x = 10;          // internal linkage, one copy per TU
inline constexpr int y = 10;   // external linkage, one object

struct S {
	static constexpr int z = 5; // implicitly inline since C++17, external linkage
};
```

### Note
Compiler may not allocate storage for `x` due to optimization reasons. However in some ways programmer can force it:
```cpp
constexpr int x{7};
std::cout << &x;
```

## constexpr Functions

Not every function can be a `constexpr` function. The restrictions depend on the C++ standard version:

- **virtual:** A `constexpr` function cannot be `virtual` before C++20. Since C++20, `constexpr virtual` functions are allowed.
- **Types:** The return type and parameter types must be literal types (until C++23, where this requirement was relaxed).
- **Function body:** The body must obey the rules required for constant evaluation.
  - `try` blocks: not allowed before C++20. Since C++20 a `try` block may appear, but evaluating a `throw` expression is never a constant expression, so a constant evaluation cannot end with a thrown exception.
  - `goto` and labels (other than `case`/`default`), definitions of non-literal variables, and definitions of `static` or `thread_local` variables: not allowed in the body until C++23. Since C++23 they may appear in the body, but a constant evaluation cannot pass through the definition of a `static`, `thread_local` or non-literal variable.
- **At least one constant call:** Until C++23, if no set of arguments could ever produce a constant expression, the program is ill-formed, no diagnostic required. This requirement was removed in C++23.

The main characteristic of `constexpr` functions: if the return type, parameter types and local variable types are literal types, and the arguments are constant expressions, then the return value can be obtained at compile time. When a call is evaluated at compile time, it requires fewer operations at run time. If the arguments are not constant expressions, the function simply runs at run time like a normal function.

`constexpr` functions are implicitly `inline`.

### Compile-time evaluation

```cpp
constexpr int foo(int x) {
	return x * x;
}

int bar(int x) {
	return x * x;
}

int main()
{
	auto x = foo(5);			// even if most compilers calculate the return value at compile time, the standard doesn't ensure it
	auto y = bar(5);			// neither the variable nor the function is constexpr, nevertheless compilers can optimize and calculate the return value at compile time
	constexpr auto z = foo(5);	// calculation will be done at compile time, this is assured by the standard
}
```

### consteval and constinit

- `consteval` (C++20) declares an *immediate function*: every call must produce a constant, i.e. it is always evaluated at compile time.
- `constinit` (C++20) can be applied to variables with static or thread storage duration. It guarantees constant initialization (no dynamic initialization), but the variable is **not** `const`, so it can be modified later.

```cpp
consteval int sq(int x) { return x * x; }

constinit int counter = sq(4); // initialized at compile time, still modifiable

int main()
{
	int n = 3;
	// int a = sq(n);  // error, n is not a constant expression
	int b = sq(3);     // ok, evaluated at compile time
	++counter;         // ok, constinit does not imply const
}
```

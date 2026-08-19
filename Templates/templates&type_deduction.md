# Generic Programming and Templates

In this article, the fundamentals of templates, including parameterization and instantiation, will first be introduced. The mechanisms used by the compiler to deduce template arguments will then be examined. These concepts will subsequently be used to explain auto type deduction, forwarding references, braced-init-lists, and finally two-phase lookup.

Briefly speaking, the term **generic programming** denotes the style of programming that is independent of types. For example, C can achieve type-independent code using mechanisms such as `void*`.
However, this approach comes at the cost of type safety and is commonly referred to as **type erasure**. In C++, runtime polymorphism through mechanisms such as inheritance and virtual dispatch can also be used to work with objects without knowing their concrete types at compile time. On the other hand, C++ templates enable type-safe generic programming while preserving type information at compile time.

Templates allow the compiler to _generate specialized code_ at compile time based on template arguments. Templates are primarily a mechanism for generic programming, while **Template Metaprogramming (TMP)** refers to using templates to perform computation or make decisions at compile time. The main kinds of templates are:

- function template
- class template
- alias template(C++11)
- variable template(C++14)
  
**Concepts** are not templates themselves, but a way to constrain templates.
- concepts(C++20)

### Syntax: 
```cpp
template<comma-separated-list-of-parameters>
```

Template parameters can be:

- type parameter   		--> template<typename T>
- non-type parameter 	--> template<int n>
- template template parameter → a template used as a template parameter (rare usage). Example:
  ```cpp
  template<template<typename> class Container>
  ```

To instantiate a template, the compiler needs to determine the template arguments corresponding to its template parameters. The compiler can obtain this information in three ways:

- Explicit template argument --> `vector<int> x{1, 2, 3}`
- Deduction:
	- Template Argument Deduction - TAD (It was applicable only for function templates until C++17)
	- Class Template Argument Deduction - CTAD (C++17)
- Default template argument --> `template<typename T = int>`

## Function Templates

Function templates are functions that are parameterized to represent a family of functions. The keyword `typename` introduces a type parameter. The process of substituting template arguments into a template is called **instantiation**. It results in a **specialization**(instance) of a template. 

As we mentioned above, when calling a function template, template arguments do not always have to be specified explicitly. For example:
```cpp
template<typename T>
void func(T x)
{
}

int main()
{
	func<int>(42);  // T is specified explicitly as int
	func(42);       // T must be deduced
}
```

In the second function call, `func(42);`, the compiler determines the template argument from the function argument. This process is called **Template Argument Deduction (TAD)**.

## Template Argument Deduction(TAD)

Auto type deduction and template argument deduction follow very similar rules.

When a function template is called without explicitly specifying its template arguments, the compiler can often deduce them from the function arguments. If we start with the simplest case, where the template parameter directly corresponds to the function parameter type:
```cpp
template<typename T>
void func(T x)
{
}

int main()
{
    func(42);       // T is deduced as int
    func(3.14);     // T is deduced as double
    func('a');      // T is deduced as char
}
```

Conceptually, `func(42)` can be viewed as the compiler deducing `T = int` and then instantiating `func<int>`.

The compiler uses the function argument to determine the template argument `T`.

```cpp
template<typename T>
void func(T x)
{
}

int main()
{
    int i = 10;
    double d = 3.14;

    func(i);  // T = int
    func(d);  // T = double
}
```

The deduced type depends on the parameter type as well.
```cpp
template<typename T>
void func(T x); // cv-qualifiers drop and array decay and function-to-pointer conversion occur

template<typename T>
void func(T& x);
```
Example:

```cpp
template<typename T>
// Since the parameter is passed by value, top-level const is not part of the deduced `T`.
void func(T x);

int x = 10;
const int cx = 20;

func(x);   // T = int
func(cx);  // T = int
```

Example with pass by reference:

```cpp
template<typename T>
void func(T& x);

func(x);   // T = int
func(cx);  // T = const int
```

When the parameter is a reference, `T` is deduced from the referred-to type, including its cv-qualifiers.

Auto type deduction follows rules that are very similar to template argument deduction. In fact, many auto declarations can be understood by imagining an equivalent function template.

In auto type deduction, type deduction is made for the keyword `auto`, not for the variable name itself. Thus, reference and pointer declarators must be taken into account separately. 
In general, there are three cases:

1) `auto x = expr;`	-->	cv qualifiers and refs drop. Array and function decay occur. Equivalent function template is:
   ```cpp
   template<typename T>
   void func(T x);
   ```

2) `auto& x  = expr;`	-->	cv qualifiers don't drop. Array and function decay don't occur. Cannot be bound to rvalue expression. Equivalent function template is:
   ```cpp
   template<typename T>
   void func(T& x);
   ```

3) `auto&& x = expr;`	-->	This is a forwarding reference, also called a “universal reference.” When `auto&&` participates in type deduction, it can behave as a forwarding reference. The type of `x` depends on the value category of expr:  
	- if `expr` is an lvalue then `auto` will be deduced as `T&`, thus type of `x` will be T& according to reference collapsing rules.  
	- if `expr` is an rvalue(PR value or X value) then `auto` will be deduced as T&&, thus type of `x` will be `T&&` according to reference collapsing rules.  
	Equivalent function template is:
   ```cpp
   template<typename T>
   void func(T&& x);
   ```

Example:
```cpp
int main()
{
    int x{};
    const int y{};

    int a[10]{};
    const int ca[10]{};

    auto var1 = x;      // type is int
    auto var2 = y;      // type is int, const-ness drops

    auto var3 = a;      // type is int*
    auto var4 = ca;     // type is const int*, this low level const, only top level const-ness drop in copy syntax

    auto& var5 = 13;    // error, cannot be bound to rvalue expression
    auto&& var6 = 5;    // type is int&&
    auto& var7 = var6;  // type is int&. Although `var6` has type int&&, the expression var6 is an lvalue

    auto&& var8 = a;  	// type is int(&)[10]
    auto&& var9 = ca;   // type is const int(&)[10]. ca is lvalue expression, according to reference collapsing rules var should be lvalue ref
}
```

A practical way to inspect the deduced type of an expression in templates is to use the following helper class:
```cpp
template<typename T>
class TypeTeller;

template<typename T>
void fun(T)
{
    TypeTeller<T> x;
}

template<typename T>
void bar(T&)
{
    TypeTeller<T> x;
}

template<typename T>
void baz(T&&)
{
    TypeTeller<T> x;
}

int main()
{
    int arr[10]{};
    
    fun(arr);
    bar(arr);
    baz(arr);
}
```

In the example above, since `class TypeTeller` is a forward declaration(incomplete class), instantiating `TypeTeller<T>` requires a complete class definition, so the compiler reports an error and typically includes the deduced type for T in the diagnostic.

So far, auto deduction and template argument deduction have behaved very similarly. However, there is an important special case involving braced-init-lists. `auto` assumes that a braced initializer represents a `std::initializer_list`, but template type deduction does not.

```cpp
template<typename T>
void fun(T x) {}

int main()
{
	auto x = { 1,2,3 };   // OK
	fun({ 1,2,3 });       // error: A braced-init-list does not have a type by itself
}
```

Another example with further explanation:
```cpp
#include <initializer_list>

template<typename T>
void func1(T)
{
}

template<typename T>
void func2(std::initializer_list<T>)
{
}

auto createInitList()
{
    return { 1, 3, 5, 7 }; // error: auto return type deduction cannot deduce a type from a braced-init-list
}

int main()
{
    auto initList = { 1, 3, 5, 7 }; // ok, type of initList is std::initializer_list<int>
    func1({ 1, 3, 5, 7 }); 			// error: template argument deduction cannot deduce T
    func1(initList);  				// ok, type of T is std::initializer_list<int>
    func2({ 1, 3, 5, 7 }); 			// ok, T deduced as int
}
```

### Why does "{1, 3, 5, 7}" behave differently in these cases?

The key point is that `{1, 3, 5, 7}` is a **braced-init-list**, not an expression with its own type.

It can be used to initialize different types depending on the context:

```cpp
std::initializer_list<int> list{1, 3, 5, 7};
std::vector<int> vec{1, 3, 5, 7};
```

So it is important not to think of `{1, 3, 5, 7}` itself as having the type `std::initializer_list<int>`.

There is, however, a special rule for `auto` type deduction:

```cpp
auto initList = {1, 3, 5, 7};
```

Here, `auto` is deduced as:

```cpp
std::initializer_list<int>
```

This is why `func1(initList)` works: by the time `func1` is called, `initList` is an actual object with a known type.

On the other hand:

```cpp
func1({1, 3, 5, 7});
```

fails because `func1` is declared as:

```cpp
template<typename T>
void func1(T);
```

Template argument deduction needs to determine `T` from the function argument. But the braced-init-list itself has no type, so there is no `T` that can be deduced.

The second function provides the compiler with a parameter type that can be matched against the braced-init-list:

```cpp
template<typename T>
void func2(std::initializer_list<T>);
```

Here, the parameter explicitly tells the compiler that an `initializer_list` is expected. The compiler can therefore inspect the elements of the braced-init-list and deduce:

```mermaid
flowchart TD
    A["{1, 3, 5, 7}"] --> B["Elements are int"]
    B --> C["T = int"]
    C --> D["std::initializer_list<int>"]
```

Therefore:

```cpp
func2({1, 3, 5, 7});  // OK
```

Finally, this does not work:

```cpp
auto createInitList()
{
    return {1, 3, 5, 7};
}
```

Although `auto` can deduce `std::initializer_list<int>` in a variable declaration, `auto` return type deduction does not use the same special rule for a braced-init-list. The compiler therefore cannot determine the return type.

If an `initializer_list` is intended, the return type must be specified:

```cpp
std::initializer_list<int> createInitList()
{
    return {1, 3, 5, 7};
}
```

The important takeaway is:

A braced-init-list does not have a type by itself. Its meaning and resulting type depend on the context in which it is used.


Examples of template argument deduction failures:
```cpp
template<typename T>
void func1(T, T)
{
}

template<typename T>
void func2(T, T&&)
{
}

int main()
{
    // T would need to be both int and unsigned int, so deduction fails
	func1(1, 5u); 
	int x{};

	// T is deduced differently from the two parameters (int vs int&), so template argument deduction fails
	func2(x,x);   
}
```

So far, we have focused on how template arguments are determined. But when does the compiler actually check the template body? This leads us to one of the defining characteristics of C++ templates: two-phase lookup.

## Translation of Templates

Names in templates are generally handled in two phases. This mechanism is commonly referred to as **two-phase lookup**.

**First phase**:
- At the template definition stage, the compiler checks everything that can be checked without knowing the template arguments. This includes:
	- Syntax errors are discovered, such as missing semicolons.
	- Using unknown names (type names, function names, …) that don’t depend on template parameters are discovered.
	- Static assertions that don’t depend on template parameters are checked.

- If there are multiple template parameters, ambiguity conditions are checked.

**Second phase**:
- At instantiation time, the template code is checked (again) to ensure that all code is valid. That is, now especially, all parts that depend on template parameters are
double-checked.

Example:
```cpp
template<typename T>
void func(T x)
{
    foo(x);  // dependent call; possible to find x with ADL, lookup may be performed again at instantiation
	x.bar(); // dependent member access; validity depends on T
	baz();   // non-dependent name; error is detected immediately
}
```

## Code Generation: Templates vs. Standard Functions

As we explained above, C++ compiler acts as a code generator for templates. It instantiates a template for each required set of template arguments, producing a corresponding specialization.

### Type-Based Selection (`template<typename T>`)
  
Each unique type results in a distinct function template specialization.

```cpp
template<typename T>
void f(T n) {}

f(1);   // T is int -> f(int) is instantiated
f(5);   // T is int -> Reuse f(int). No new specialization
f(1.0); // T is double -> f(double) is instantiated
```

### Value-Based Selection (`template<int N>`)
  
For Non-type Template Parameters (NTTP), the value itself is part of the function's identity (the signature). Every unique value of `N` results in a distinct function template specialization. The compiler may generate separate code for each specialization.
```cpp
template<int N>
void g() {}

g<1>(); // N=1 -> g<1>() is instantiated
g<5>(); // N=5 -> g<5>() is instantiated
```

### Standard Functions (`void h(int n)`)

Standard functions are compiled only once, regardless of how many different values are passed to them.

```cpp
void h(int n) {}

h(1); // Calls the single instance of h(int)
h(5); // Calls the same instance of h(int)
```

## Abbreviated Template Syntax

- Since C++20, function templates can also be written using abbreviated function template syntax:

```cpp
void fun(auto x, auto y)
{
}
```

This is equivalent to:

```cpp
template<typename T, typename U>
void bar(T x, U y)
{
}
```

## Trailing return type (C++11)

Trailing return type syntax is typically used in function templates. Basic example to understand 

Example:
```cpp
auto baz(int) -> int
{
}
```

is equivalent to:

```cpp
int baz(int)
{
}
```
This syntax is particularly useful in scenarios where it enhances the readability of complex return types.


```cpp
int bar(int);

int (*foo()) (int) // return type is int(*)(int). Functions cannot return function type, but pointer to function type
{
	return bar;
}
```

is equivalent to:

```cpp
auto baz() -> int(*)(int)
{
	return bar;
}
```

Another example:

```cpp
int arr[15];

int (&fun())[15]
{
	return a;
}
```

is equivalent to:

```cpp
auto func() -> int (&)[15]
{
	return arr;
}
```

In practice, this syntax is most commonly used when the return type depends on template parameters.
```cpp
template<typename T, typename U>
// The trailing return type allows the return type to depend on function parameters, which are not in scope at the beginning of the declaration.
auto sum(T x, U y) -> decltype(x + y) 
{
	return x + y;
}
```

## Auto return type (C++14)

The compiler deduces the return type from the function's return statements. This is known as Return Type Deduction.

```cpp
auto sum(int x, int y)
{
    return x + y;
}

```
- If a function has multiple return statements, they must all deduce to the same type; otherwise, it’s a compilation error.

- The function definition (the body) must be visible to the compiler at the point of call for deduction to occur.

- In a recursive function, the return type must be deducible before a recursive call that depends on it is instantiated.


## References
1) C++Templates[Vandevoorde-Josuttis]
2) Effective_Modern_C++[Scott_Meyers]

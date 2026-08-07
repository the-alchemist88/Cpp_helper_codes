# Copy Elision

In certain situations, an object is constructed directly in its final storage, avoiding the creation of intermediate objects. Although the syntax may appear to involve a copy or move operation (for example, copy initialization), no copy or move constructor is actually invoked. This omission of copy or move construction is known as **copy elision**.

Until C++17, copy elision was an optional compiler optimization that allowed unnecessary copy or move constructor calls to be omitted. Since C++17, however, the language rules were changed so that, in certain situations, a prvalue no longer creates a temporary object that is later copied or moved. Instead, the destination object is constructed directly. As a result, these cases are no longer merely an optimization but part of the language semantics.

This behavior is commonly referred to as **mandatory copy elision**. However, some C++ programmers consider this term a misnomer because there is no copy or move operation to elide—the intermediate object never exists.

## Common guaranteed copy elision cases

Example 1:

```cpp
class Myclass
{
public:
    Myclass() = default;

    Myclass(const Myclass&) = delete;
    Myclass(Myclass&&) = delete;
};

int main()
{
	Myclass mx1 = Myclass{}; // OK: Neither move or copy ctor is required
    Myclass mx2(Myclass{});  // OK: Neither move or copy ctor is required
}
```

Example 2:

```cpp
class Myclass
{
public:
	Myclass()
	{
		std::cout << "Myclass()\n";
	}

	explicit Myclass(int x)
	{
		std::cout << "Myclass(int x)\n";
	}

	Myclass(Myclass&& other)
	{
		std::cout << "Myclass(Myclass&& other)";
	}

	Myclass(const Myclass& other) 
	{
		std::cout << "Myclass(const Myclass& other)\n";
	}
};

void foo(Myclass mx){}

int main()
{
	foo(Myclass{10}); 	// At first glance, one might expect a temporary object to be constructed using the Myclass(int x) ctor.
						// Prior to C++17, one could think that a temporary object would first be created and then moved into the parameter object.
						// However this is a typical copy elision case.
}
```

Both initializations in example 1 and 2 construct the destination object directly from the prvalue. No temporary object is materialized, therefore neither the copy constructor nor the move constructor is required. This is guaranteed by the language since C++17.

Without copy elision this code would give the following output(can be tested with "-fno-elide-constructors" option in GCC):
```text
Myclass(int x)
Myclass(Myclass&& other)
```
But instead the output is(when compiled as C++17):
```text
Myclass(int x)
```

## General Copy Elision Cases:

### Guaranteed Copy Elision (C++17)

#### Case 1: Initialization from a prvalue of the same type (mandatory since C++17)

In the initialization of an object, when the initializer is a prvalue of the same class type (ignoring cv-qualification) as the target object, since C++17, the language guarantees copy elision. For instance the following situation fits in this case: if function has a parameter of any class type and this function is called via a PR value expression such as `Myclass{10}`. In the above example, foo function takes `Myclass{10}` argument as an initializer expression for `Myclass mx` object when calling `foo(Myclass{10})`. The prvalue initializes the function parameter directly, so no separate temporary object is materialized.
#### Case 2: Returning a prvalue (URVO - Unnamed Return Value Optimization)

When a prvalue is the operand of a return statement, this variant of copy elision is known as URVO(In C++17 and later, URVO is mandatory and no longer considered a form of copy elision)

### Optional copy elision

#### Case 1: Named Return Value Optimization(NRVO) (still an optimization)

In a return statement, when the operand is the name of a non-volatile object with automatic storage duration, which isn't a function parameter or a catch
clause parameter, and which is of the same class type (ignoring cv-qualification) as the function return type. This variant of copy elision is known as NRVO. Example:
```cpp
#include <iostream>

class Myclass
{
public:
    Myclass() { std::cout << "Myclass() is called for " << this << "\n"; };
    Myclass(const Myclass&) { std::cout << "Myclass(const Myclass&) is called for " << this << "\n"; }
    //Myclass(const Myclass&) = delete; // uncommenting this line will cause compiler to throw error because of f_NRVO funciton
    Myclass(Myclass&&) { std::cout << "Myclass(Myclass&&) is called for " << this << "\n"; }
    ~Myclass() { std::cout << "~Myclass() is called for " << this << "\n"; }
};

Myclass f_URVO() // URVO - unnamed return value optimization. Although historically called URVO, since C++17 this is no longer an optimization but part of the language semantics.
{
    std::cout << "f_URVO() is called\n";
    return Myclass{};
}

Myclass f_NRVO() // NRVO - named return value optimization. NRVO is not mandatory, an accessible copy or move constructor is still required even though f_NRVO doesn't call it
{
    std::cout << "f_NRVO() is called\n";
    Myclass m;
    std::cout << "Named object is constructed\n";
    return m; // eligible for move construction if NRVO is not performed
}

int main()
{
    auto obj1 = f_URVO();
    std::cout << "f_URVO() returned\n\n";
    auto obj2 = f_NRVO();
    std::cout << "f_NRVO() returned\n\n";
}
```
Output for C++17:  
```text
f_URVO() is called  
Myclass() is called for 0x7ffc1ffc046f  
f_URVO() returned  

f_NRVO() is called  
Myclass() is called for 0x7ffc1ffc046e  
Named object is constructed  
f_NRVO() returned  

~Myclass() is called for 0x7ffc1ffc046e  
~Myclass() is called for 0x7ffc1ffc046f
```
Output for C++17 with -fno-elide-constructors flag:  
```text
f_URVO() is called  
Myclass() is called for 0x7ffe6d66074f  
f_URVO() returned  

f_NRVO() is called  
Myclass() is called for 0x7ffe6d66071f  
Named object is constructed  
Myclass(Myclass&&) is called for 0x7ffe6d66074e  
~Myclass() is called for 0x7ffe6d66071f  
f_NRVO() returned  

~Myclass() is called for 0x7ffe6d66074e  
~Myclass() is called for 0x7ffe6d66074f  
```
Using -fno-elide-constructors flag, which will prevent non mandotary copy elision, compiler calls move ctor for obj2(0x7ffe6d66074e) and then calls dtor for named object in f_NRVO() function. On the other hand,
without any flag, named object and obj2 are the same object.  

Running the same code with C++14 without any copy elision, 2 copy/move ctors should be called for each object initialization. First is for constructing the temporary objects(via return expression) that will initialize obj1 and obj2 where the functions are called, second is for constructing of obj1 and obj2.Since function call expressions are PR value expressions, move ctor is first choice for obj1 and obj2.  

Output with -fno-elide-constructors option in GCC for C++14:
```text
f_URVO() is called  
Myclass() is called for 0x7ffc2d9a683f  
Myclass(Myclass&&) is called for 0x7ffc2d9a686e  
~Myclass() is called for 0x7ffc2d9a683f  
Myclass(Myclass&&) is called for 0x7ffc2d9a686d  
~Myclass() is called for 0x7ffc2d9a686e  
f_URVO() returned  

f_NRVO() is called  
Myclass() is called for 0x7ffc2d9a683f  
Named object is constructed  
Myclass(Myclass&&) is called for 0x7ffc2d9a686f  
~Myclass() is called for 0x7ffc2d9a683f  
Myclass(Myclass&&) is called for 0x7ffc2d9a686c  
~Myclass() is called for 0x7ffc2d9a686f  
f_NRVO() returned  

~Myclass() is called for 0x7ffc2d9a686c  
~Myclass() is called for 0x7ffc2d9a686d  
```
Note that even though m is an lvalue expression, the language has a special rule for return statements. When a local automatic object is returned by value, overload resolution treats it as a move candidate, so the move constructor is preferred over the copy constructor if one is available.. Straightforward expectation would be it should return an lvalue expression, thus normally it should use copy initialization, however, move ctor kicks in because the compiler treats the returned local object as a move candidate and prefers the move constructor. It is not a new rule, since modern C++ this case is applied in this way. However, some programmers that are unaware of this rule, may want to reassure calling move ctor by using std::move(name) in return statement. This usage is called pessimistic move and must be avoided since it blocks copy elision. Pessimistic move example:

```cpp
class Myclass
{
public:
    Myclass() { std::cout << "Myclass() is called for " << this << "\n"; };
    Myclass(const Myclass&) { std::cout << "Myclass(const Myclass&) is called for " << this << "\n"; }
    Myclass(Myclass&&) { std::cout << "Myclass(Myclass&&) is called for " << this << "\n"; }
    ~Myclass() { std::cout << "~Myclass() is called for " << this << "\n"; }
};

Myclass pess_move()       
{                               
    Myclass x;
    return std::move(x); // programmer tries to trigger move semantics by changing the value category of a named object but it blocks NRVO, don't use pessimistic move.
						 // return x and return std::move(x) have different effect
}
int main()
{
    Myclass m(pess_move()); // will call move ctor for m
}
```
**Note**: Other historical copy elision contexts (throw expressions and catch clauses) are omitted because they are rarely encountered in modern C++ code.

## Copy ctor vs Move ctor vs Copy elision

If we compare copy ctor, move ctor and copy elision in terms of efficiency;

1) For members of trivial types (such as int, double, pointers, or arrays of them), moving is effectively identical to copying because these types have no resources to transfer ownership of. Consequently, a compiler-generated move constructor offers no performance advantage over a compiler-generated copy constructor in such cases. Example:
```cpp
class Myclass
{
	int arr[100];
	double x,y,z;
}
```
For the class above; compiler generated, implicitly declared defaulted move ctor and copy ctor won't have any difference.
```cpp
class Myclass
{
	int arr[100];
	double x,y,z;
	string str;
}
```
However for this class above; moving and copying will differ because of string element. Move ctor will change the pointers inside of string object but copy ctor will do deep copy.

2) Nevertheless copy elision is the most favorable among three in terms of efficiency, because it avoids creating intermediate objects and constructs the result directly in the destination. In other words, it uses the same object - no additional copy or move construction is performed.
   
## Conclusion
Guaranteed copy elision does not mean that the compiler optimizes away a copy or move operation. Instead, the standard defines the program such that no copy or move operation ever exists. Consequently, the copy/move constructor does not even need to be accessible in these cases.

There is usually no need to avoid temporary objects in modern C++, since they often enable guaranteed copy elision. This is a considerable efficiency advantage.


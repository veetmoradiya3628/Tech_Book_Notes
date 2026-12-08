
- Classes into its separate files
- API as function declaration
- Parent and child class functions 
- Debugging with debugger and debug points

- Classes in Go lang will be represented using `struct`
	- Good practice to have Constructor method for new object/instance creation of struct
	- Add additional methods to struct using `func (var struct_name) MethodName(args) return_type {}`
	- Ex.
		```
		type Car struct {}
		
		func Constructor(param type) {}
		
		func (var *Car) MethodA() returnType {}
		
		func (var *Car) MethodB() returnType {}
		```
- Enums in Go can be represented using constants
	- `const name = value`
	- Multiple constants can be grouped using parentheses 
		- `const ( StatusOK = 200, StatusError = 500)`
	- Ex.
		```
		type Color int
		
		const (
			Red Color = iota
			Green
			Yellow
		)
		
		func (c Color) Name() string {
			switch c {
			case Red:
				return "RED"
			...
			}
		}
		```
- Interfaces in Go can be represented using `interfaces` type and many structs can implement the shared methods defined in interface
- Encapsulation in Go represented using `struct` with constructor and its methods defined
- Abstraction in Go represented using inheritances that specifies method signatures without providing implementation, hiding internal details from the user
- Polymorphism in Go - This is realized when different types implement the same **interface**, allowing them to be treated uniformly and enabling **dynamic dispatch** at runtime.
- Inheritance - **Golang does not support traditional class-based inheritance** found in languages like Java or C++. ⁠ Instead, Go achieves code reuse and polymorphism through **struct embedding** and **interfaces**, adhering to a **composition over inheritance** philosophy.

- Class Relationships
	- can be represented using struct field in Go lang
	- Aggregation - Has A Weak Ownership by field of slide as a struct parameter
	- Composition - Part of - Strong Ownership by field it self but it can not exist without parent struct who is holding it
	
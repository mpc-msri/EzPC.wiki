# EzPC Wiki Page
EzPC provides a very C like programming interface. Here is a documentation on how to code in EzPC.

## Data Types
Here are the data types supported by EzPC. These data types are based on the type of underlying cryptographic secret sharing which can be **arithmetic** or **boolean**. By default, EzPC uses arithmetic shares for integers.

Here **Secret** data types are the ones whose values are kept secret from each participating party during the protocol and **Public** types are not hidden and known to all parties (e.g. constants).
### Secret Integer Data Types
* `int32_al`: represents 32-bit signed integers which are arithmetically shared.
* `uint32_al`: represents 32-bit unsigned integers; arithmetically shared.
* `int64_al`: represents 64-bit signed integers; arithmetically shared.
* `uint64_al`: represents 64-bit unsigned integers; arithmetically shared.
* `int32_bl`: represents 32-bit signed integers which are boolean shared.
* `uint32_bl`: represents 32-bit unsigned integers; boolean shared.
* `int64_bl`: represents 64-bit signed integers; boolean shared.
* `uint64_bl`: represents 64-bit unsigned integers; boolean shared.
### Secret Boolean Data Types
* `bool_bl`: represents a single bit boolean value; boolean shared.
### Public Integer Data Types
* `int32_pl`: represents public 32-bit signed integers.
* `uint32_pl`: represents public 32-bit unsigned integers.
* `int64_pl`: represents public 64-bit signed integers.
* `uint64_pl`: represents public 64-bit unsigned integers.
### Public Boolean Data Types
* `bool_pl`: represents a public boolean single bit value.
### Non-primitive Data Types
* Arrays: EzPC supports arrays of the above mentioned data types. To define an array of `uint32_al` with size = 2, for example, this is the syntax `uint32_al[2] arr;`
### Global Data
* `int32`: represents public 32-bit signed integers.
* `uint32`: represents public 32-bit unsigned integers.
* `int64`: represents public 64-bit signed integers.
* `uint64`: represents public 64-bit unsigned integers.
### Constants
Every constant in EzPC should carry a suffix to disambiguate its representation.
* 32-bit signed constants don't require a suffix. For e.g. `101`.
* 32-bit unsigned constants should be suffixed with `u`. For e.g. `101u`.
* 64-bit signed constants should be suffixed with `L`. For e.g. `101L`.
* 64-bit unsigned constants should be suffixed with `uL`. For e.g. `101uL`.
## Variable and Function Naming
Functions and variables in EzPC **cannot** have `_` (an underscore) in their names.
## Comments in EzPC
EzPC supports multiline comments (OCaml style) by enclosing the code between `(*` and `*)`.
## Functions in EzPC
An EzPC program code, much like a C/C++ program, should have a main function in it. It can be defined as:
``` 
def void main()
{
(* body of main function *)
}
```
Any other function, say `foo(x, y)`, where `x` is `uint32_al` and `y` is `uint32_al[2]` (size 2 array) and returns nothing, can be defined as:
```
def void foo(uint32_al x, uint32_al[2] y)
{
(* function body *)
}
```
If `main()` function has to call `foo`, then the code looks like:
```
def void main()
{
uint32_al x = 9u; (* assigning a constant value *)
uint32_al[2] y;
foo(x, y); 
}
```
### Functions With Non-void Return Type
Any function, say `foo(x, y)`, where `x` is `uint32_al` and `y` is `uint32_al[2]` (size 2 array) and returns `int32_al`, can be defined as:
```
def int32_al foo(uint32_al x, uint32_al[2] y)
{
(* function body *)
(* Example of returning *)
(*
int32_al z;
...
return z;
*)
}
```
**NOTE**: A function in EzPC can only return **Primitive Data Types**.


A function can be called in 2 forms: **expression form** and **statement form**. Based on the form, there are some EzPC specifics which are defined below.
* Expression form: `int32_al z = foo(x, y)`

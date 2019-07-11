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

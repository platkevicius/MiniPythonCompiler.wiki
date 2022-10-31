## Semantik
The following examples roughly describe the semantics of the translated MiniPython language.

### Types
#### Numbers
MiniPython supports floats and signed integers. E.g.
```
positive: int = 4711
negative: int = -815
pi: float = 3.14
negativePi: float = -3.14
copied: int = -positive
```

Implicit coercion happens only from integer -> float.

#### Classes
```
class MyClass
  field1: int
  field2: bool
  field3: float

record: MyClass = new MyClass()
record.field1 = 10
record.field2 = true
record.field3 = 47.11
```


#### Fixed length arrays
Fixed length arrays are given a fixed size and their elements are allocated sequentially in memory.
The bounds are checked at runtime
E.g.:
```
arr: int[] = new int[10]

def create_array(len: int) -> int[]:
  return new int[len]

arr2: int[] = create_array(3)
arr2[5] = 4711 # runtime error due to OOB access
```

#### Type annotations
Type annotations are specified with a colon followed by a type name after a variable or parameter.
For a procedure, the return type is specified with `->`.
Type annotations give additional information to the type checker.
For example:
```
def invalid() -> bool:
  foo: float = 47.11
  return foo # invalid return type
```

#### Optional
MiniPython is gradually typed (see https://wphomes.soic.indiana.edu/jsiek/what-is-gradual-typing/).
If annotations are omitted or the type `any` is used, the corresponding variable, parameter or procedure has a dynamic type.
The example above without type annotations would generate a runtime error.
```
def invalid():
  foo = 47.11
  return foo # runtime error
```


### Operators
For integers and floats, MiniPython supports the operators `+`, `-`, `*`, `/` with their usual meaning.
Furthermore, integers support modulo (`%`).

### Procedures
Procedures are specified with the `def` keyword, like in Python.
For example
```
def fib(num: int) -> int:
  if num < 1:
    return -1

  if num == 1:
    return 1

  if num == 2:
    return 2

  return fib(num - 1) + fib(num - 2)


### Schema and Model

```python
from validr import T, modelclass

schema1 = T.dict(
    id=T.int.desc('The unique identifier for a product'),
    name=T.str.desc('Name of the product'),
    price=T.float.exmin(0),
    tags=T.list(
        T.str.minlen(1)
    ).unique
)

schema2 = T({
    "$self": "dict",
    "id": "int.desc('The unique identifier for a product')",
    "name": "str.desc('Name of the product')",
    "price": "float.exmin(0)",
    "tags": [
        "list.unique",
        "str.minlen(1)"
    ]
})

@modelclass
class Product:
    id=T.int.desc('The unique identifier for a product')
    name=T.str.desc('Name of the product')
    price=T.float.exmin(0)
    tags=T.list(
        T.str.minlen(1)
    ).unique

# they are equalment
assert schema1 == schema2 == Product
# the same content after convert to JSON string
assert str(schema1) == str(schema2) == str(Product.__schema__)
# is hashable，can be dict's key
assert hash(schema1) == hash(schema2) == hash(Product.__schema__)
```

### Compiler

Schema should be compiled before validate data,
there are 2 reasons:

1. compile is slower than validate, and we only compile schema once, this can improve performance.
2. the schema can be extented on compile time, eg: custom validators.

```python
from validr import Compiler, modelclass

compiler = Compiler()

validate = compiler.compile(schema)

@modelclass(compiler=compiler)
class Model:
    pass
```

### Model class

Model class is a convenient way to use schema, it's inspired by data class but
works differently, it's much simpler and easy to use.

define a base model, you can provide compiler and/or make the model immutable:

```python
from validr import T, modelclass, asdict, fields

@modelclass # or @modelclass(compiler=compiler, immutable=False)
class Model:
    # define common fields and methods here
    # __init__, __repr__ and __eq__ will auto created if not exists

    # do something after init
    def __post_init__(self):
        pass
```

define models by inheritance:

```python
class User(Model):
    id = T.int
    age = T.int.default(18)
    name = T.str
```

schema slice:

```python
Lite = User['id', 'name']
assert Lite == T.dict(
    id=T.int,
    name=T.str,
)
```

use the model:

```python
user = User(id=1, name='test')
# convert model to dict
asdict(user)
# get fields
fields(user)  # or fields(User)
# get the schema
T(user)  # or T(User)
```

### Validate

```python
>>> from validr import T, Compiler, Invalid
>>> f = Compiler().compile(T.int.min(0).max(9))
>>> f("3")
3
>>> f(-1)
...
validr._exception.Invalid: value must >= 0
>>> f("abc")
...
validr._exception.Invalid: invalid int
```

### Handle Exception

#### Exceptions

```
ValidrError
  - Invalid
  - SchemaError
```

#### Handle Invalid:

```python
f = Compiler().compile(
    T.dict(
        numbers=T.list(T.int)
    )
)
try:
    f({"numbers":[1,'x']})
except Invalid as ex:
    print(ex.message)
    print(ex.position)
>>>
invalid int
numbers[1]
>>>
```

#### Report error position:

`mark_index` and `mark_key` are used to add position infomations to ValidrError or it's subclass(eg: Invalid and SchemaError) object.

```python
from validr import mark_index, mark_key, ValidrError

try:
    with mark_index(0):
        with mark_key('key'):
            with mark_index(-1):  # `-1` means the position is uncertainty
                raise ValidrError('message')
except ValidrError as ex:
    print(ex.position)  # [0].key[], the `[]` is corresponding to mark_index(-1)
```
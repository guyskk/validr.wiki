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
UserID = User['id']
assert UserID == T.int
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
T(User)
# replace fields
user2 = User(user, name='replaced')
```

validate:

```
>>> user.id = 'abc'
...
validr._exception.Invalid: invalid int in id
>>> User(id='abc')
...
validr._exception.Invalid:
+------+-------------+
| Key  | Error       |
+------+-------------+
| name | required    |
| id   | invalid int |
+------+-------------+
```
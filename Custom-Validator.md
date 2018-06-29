### Custom Validator

`validator()` decorater is used to create validator, and it can make you validator support params `default`, `optional`, `desc`.

string like validator should use `@validator(string=True)` decorator,
it will treat the empty string as None, more suitable for default and optional semantic.

A general custom validator:

```python
from validr import T, validator

@validator(string=True)
def xxx_validator(compiler, items=None, some_param=None):
    """Custom validator

    Params:
        compiler: can be used for compile inner schema
        items: optional, and can only be scalar type, passed by schema in `T.validator(items)` form
        some_param: other params
    Returns:
        validate function
    """
    def validate(value):
        """Validate function

        Params:
            value: data to be validate
        Returns:
            valid value or converted value
        Raises:
            Invalid: value invalid
        """
        return value
    return validate

# use custom validators
compiler = Compiler(validators={
    # name: validator
    'xxx': xxx_validator,
})
```

Example, time interval validator:

```python
from validr import T, validator, SchemaError, Invalid, Compiler

UNITS = {'s':1, 'm':60, 'h':60*60, 'd':24*60*60}

def to_seconds(t):
    return int(t[:-1]) * UNITS[t[-1]]

@validator(string=False)
def interval_validator(compiler, min='0s', max='365d'):
    """Time interval validator, convert value to seconds

    Supported time units:
        s: seconds, eg: 10s
        m: minutes, eg: 10m
        h: hours, eg: 1h
        d: days, eg: 7d
    """
    try:
        min = to_seconds(min)
    except (IndexError,KeyError,ValueError):
        raise SchemaError('invalid min value') from None
    try:
        max = to_seconds(max)
    except (IndexError,KeyError,ValueError):
        raise SchemaError('invalid max value') from None
    def validate(value):
        try:
            value = to_seconds(value)
        except (IndexError,KeyError,ValueError):
            raise Invalid("invalid interval") from None
        if value < min:
            raise Invalid("interval must >= {} seconds".format(min))
        if value > max:
            raise Invalid("interval must <= {} seconds".format(max))
        return value
    return validate

compiler = Compiler(validators={"interval": interval_validator})
f = compiler.compile(T.interval.max('8h'))
>>> f('15m')
900
>>> f('15x')
...
validr._exception.Invalid: invalid interval
>>> f('10h')
...
validr._exception.Invalid: interval must <= 28800 seconds
>>> f = compiler.compile(T.interval.default('5m'))
>>> f(None)
300
>>> compiler.compile(T.interval.max('12x'))
...
validr._exception.SchemaError: invalid max value
```

Another example, enum validator:

```python
@validator(string=False)
def enum_validator(compiler, items):
    items = set(items.split())
    def validate(value):
        if value in items:
            return value
        raise Invalid('value must be one of {}'.format(items))
    return validate

compiler = Compiler(validators={'enum': enum_validator})
f = compiler.compile(T.enum("A B C D"))
>>> f('A')
'A'
>>>
```

Note：`items` can only be scalar type, so it's no ambiguity when convert schema to JSON.

#### Create enum validator:

```python
from validr import T, Compiler, create_enum_validator

abcd_validator = create_enum_validator('abcd', ['A', 'B', 'C', 'D'])
compiler = Compiler(validators={"abcd": abcd_validator})
f = compiler.compile(T.abcd.default("C"))

>>> f('A')
'A'
>>> f('X')
...
validr._exception.Invalid: invalid abcd, expect one of ['A', 'B', 'C', 'D']
```

#### Create regex validator:

```python
from validr import T, Compiler, create_re_validator

regex_time = r'([01]?\d|2[0-3]):[0-5]?\d:[0-5]?\d'
time_validator = create_re_validator("time", regex_time)
compiler = Compiler(validators={"time": time_validator})
f = compiler.compile(T.time.default("00:00:00"))

>>> f("12:00:00")
'12:00:00'
>>> f("12:00:123")
...
validr._exception.Invalid: invalid time
>>> f(None)
'00:00:00'
>>>
```
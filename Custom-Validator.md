All validators support common parameters below, they are omitted in the following document:
- `default=None`
- `optional=False`
- `desc=None`
- `invalid_to=None`
- `invalid_to_default=False` 

```python
# List
list(minlen=0, maxlen=1024, unique=False)

# Dict
dict()

# Integer
int(min=-sys.maxsize, max=sys.maxsize)

# Boolean
bool()

# Float, exmin: exclusive min value, exmax: exclusive max value
float(min=-sys.float_info.max, max=sys.float_info.max,
    exmin=-sys.float_info.max, exmax=sys.float_info.max)

# String
str(minlen=0, maxlen=1024*1024, escape=False, accept_object=False)

# Date, Time and Datetime, default format is ISO8601
date(format='%Y-%m-%d', object=False)
time(format='%H:%M:%S', object=False)
datetime(format='%Y-%m-%dT%H:%M:%S.%fZ', object=False)

# Email address
email()

# IP address
ipv4(object=False)
ipv6(object=False)

# URL, object type: urllib.parse.ParseResult
url(scheme='http https', maxlen=256, object=False)

# UUID
uuid(version=None, object=False)

# Phone number, allow `+86` prefix, only support 11 digits phone number
phone()

# Chinese idcard
idcard()
```

All string-like validators(str, date, datetime, email...) should treat empty string as None.  
All bool type params' default value is False,
custom validators should follow this guideline.

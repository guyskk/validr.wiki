All validators support common parameters below, they are omitted in the following document:
- `default=None`
- `optional=False`
- `desc=None`
- `invalid_to=None`
- `invalid_to_default=False` 

All string-like validators(str, date, datetime, email...) should treat empty string as None.  
All bool type params' default value is False,
custom validators should follow this guideline.

```python
# List
list(minlen=0, maxlen=1024, unique=False)

# Dict
dict()

# Enum
enum([...values])

# Union
T.union([...schemas])
T.union(xxx=schema, ...).by(field)

# Any
# any()

# Integer
int(min=-sys.maxsize, max=sys.maxsize)

# Boolean
bool()

# Float, exmin: exclusive min value, exmax: exclusive max value
float(min=-sys.float_info.max, max=sys.float_info.max,
    exmin=-sys.float_info.max, exmax=sys.float_info.max)

# String, escape: HTML escape, strip: strip whitespace, match: regex string
# accept_object: accept any type objects and convert it by str() function
str(minlen=0, maxlen=1024*1024, escape=False, strip=False, match=str, accept_object=False)

# Date, Time and Datetime, default format is ISO8601
date(format='%Y-%m-%d', object=False)
time(format='%H:%M:%S', object=False)
datetime(format='%Y-%m-%dT%H:%M:%S.%fZ', object=False)

# Go's duration string, such as "300ms", "-1.5h" or "2h45m". 
# Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h".
# Extended time units are "d", "w", "mo", "y".
timedelta(extended=False, object=False)

# Email address
email()

# IP address
ipv4(object=False)
ipv6(object=False)

# URL, object type: urllib.parse.ParseResult
url(scheme='http https', maxlen=256, object=False)

# Slug Text
slug()

# UUID
uuid(version=None, object=False)

# Phone number, allow `+##` country prefix, only support 11 digits phone number
phone()

# Chinese idcard
idcard()
```



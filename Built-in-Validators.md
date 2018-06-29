```python
# List
list(minlen=0, maxlen=1024, unique=False, default=None, optional=False)

# Dict
dict(optional=False)

# Integer
int(min=-sys.maxsize, max=sys.maxsize, default=None, optional=False)

# Boolean
bool(default=None, optional=False)

# Float, exmin: exclusive min value, exmax: exclusive max value
float(min=-sys.float_info.max, max=sys.float_info.max,
        exmin=-sys.float_info.max, exmax=sys.float_info.max, default=None, optional=False)

# String
str(minlen=0, maxlen=1024*1024, escape=False,
    default=None, optional=False)

# Date, Time and Datetime, the output is string
# default format is ISO8601
date(format='%Y-%m-%d', default=None, optional=False)
time(format='%H:%M:%S', default=None, optional=False)
datetime(format='%Y-%m-%dT%H:%M:%S.%fZ', default=None, optional=False)

# Email address
email(default=None, optional=False)

# IP address
ipv4(default=None, optional=False)
ipv6(default=None, optional=False)

# URL
url(scheme='http https', maxlen=256, default=None, optional=False)

# UUID
uuid(version=None, default=None, optional=False)

# Phone number, allow `+86` prefix, only support 11 digits phone number
phone(default=None, optional=False)

# Chinese idcard
idcard(default=None, optional=False)
```

All string-like validators(str, date, datetime, email...) should treat empty string as None.  
All bool type params' default value is False,
custom validators should follow this guideline.

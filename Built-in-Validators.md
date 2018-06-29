    # List
    list(minlen=0, maxlen=1024, unique=false, default=null, optional=false)

    # Dict
    dict(optional=false)

    # Integer
    int(min=-sys.maxsize, max=sys.maxsize, default=null, optional=false)

    # Boolean
    bool(default=null, optional=false)

    # Float, exmin: exclusive min value, exmax: exclusive max value
    float(min=-sys.float_info.max, max=sys.float_info.max,
          exmin=-sys.float_info.max, exmax=sys.float_info.max, default=null, optional=false)

    # String
    str(minlen=0, maxlen=1024*1024, escape=false,
        default=null, optional=false)

    # Date, Time and Datetime, the output is string
    # default format is ISO8601
    date(format="%Y-%m-%d", default=null, optional=false)
    time(format="%H:%M:%S", default=null, optional=false)
    datetime(format="%Y-%m-%dT%H:%M:%S.%fZ", default=null, optional=false)

    # Email address
    email(default=null, optional=false)

    # IP address
    ipv4(default=null, optional=false)
    ipv6(default=null, optional=false)

    # URL
    url(scheme='http https', maxlen=256, default=null, optional=false)

    # UUID
    uuid(version=None, default=null, optional=false)

    # Phone number, allow `+86` prefix, only support 11 digits phone number
    phone(default=null, optional=false)

    # Chinese idcard
    idcard(default=null, optional=false)

All string-like validators(str,date,datetime,email...) should treat empty string as null.  
All bool type params' default value is false,
custom validators should follow this guideline.

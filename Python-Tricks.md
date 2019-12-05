### Reverse a dictionary

~~~
>>> import calendar
>>> month_num = dict((v,k) for k, v in enumerate(calendar.month_name))
>>> month_num
{'': 0, 'January': 1, 'February': 2, 'March': 3, 'April': 4, 'May': 5, 'June': 6, 'July': 7, 'August': 8, 'September': 9, 'October': 10, 'November': 11, 'December': 12}
~~~

### Parse a datetime

~~~
>>> import dateutil.parser
>>> dateutil.parser.parse('Sun 10 May 2015 13:54:36 -0700')
datetime.datetime(2015, 5, 10, 13, 54, 36, tzinfo=tzoffset(None, -25200))
~~~


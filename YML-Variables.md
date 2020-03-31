The following variables can be used in any of your YML field definitions.  Their default values are shown as well.

```
'%DOY%': Date.today.yday,
'%MONTH_NAME%': Date.today.strftime('%B'),
'%MONTH%': Date.today.month,
'%DAY%': Date.today.day,
'%DOW%': Date.today.wday,
'%DOW_NAME%': Date.today.strftime('%a'),
'%YEAR%': Date.today.year,
'%WEEK%': Date.today.cweek,
'%WEEK_START%': Date.commercial(Date.today.year, Date.today.cweek, 1),
'%WEEK_END%': Date.commercial(Date.today.year, Date.today.cweek, 5)
'%EVERTILS_CONF_TYPE_PATH': '~/.evertils/templates/type`
```
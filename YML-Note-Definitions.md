## Creating a new note from scratch

```
notebook: Daily
title: Daily Log [%MONTH_NAME% %DAY% - %DOW_NAME%]
action: create
tags:
    - day-%DOY%
    - month-%MONTH%
    - week-%WEEK%
```

## Creating a new note by copying a previous one

```
notebook: Standup
title: Standup For [%MONTH_NAME% %DAY% - %DOW_NAME%]
action: duplicate_previous
tags:
    - day-%DOY%
    - month-%MONTH%
    - week-%WEEK%
```

## Creating several notes all at once

When the action is `create_multiple`, note definitions are taken from the `notes` array.  Notes must already be defined and saved in the `~/.evertils/templates/type` directory.

```
action: create_multiple
notes:
    -
        label: Daily
        path: '%EVERTILS_CONF_PATH%/daily.yml'
    -
        label: Standup
        path: '%EVERTILS_CONF_PATH%/standup.yml'
```

## Aliases for common search terms

Use-case would be "I want to find all the times I flagged something as a note to myself today"

```
notebook: Daily
term: note to self
action: search
```

See what [variables](https://github.com/aapis/evertils/wiki/YML-Variables) are available.
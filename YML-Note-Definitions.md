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

When the action is `create_multiple`, note definitions are taken from the `notes` array.

```
action: create_multiple
notes:
    -
        notebook: Daily
        title: Daily Log [%MONTH_NAME% %DAY% - %DOW_NAME%]
        action: create
        tags:
            - day-%DOY%
            - month-%MONTH%
            - week-%WEEK%
    -
        notebook: Standup
        title: Standup For [%MONTH_NAME% %DAY% - %DOW_NAME%]
        action: duplicate_previous
        tags:
            - day-%DOY%
            - month-%MONTH%
            - week-%WEEK%
```

See what [variables](https://github.com/aapis/evertils/wiki/YML-Variables) are available.
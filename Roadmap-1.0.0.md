_This is a WIP_

## Major Features
Evertils will be split into 3 gems

- evertils-common
- evertils-client
- evertils-server

Common will be the glue library that connects to Evernote, C & S will require it and use it .  Client and Server will perform similar functions (generate notes, etc) but will be configured in different ways.

Client

- CRUD notes
- Includes both binary and library options so you can use it in other projects
- Includes test suite

Server

- CRUD notes
- Output should not be formatted, remove any calls to Notify.bubble (terminal output only)
- Binary option only
- Includes test suite
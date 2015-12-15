_This is a WIP_

## Major Features
Evertils will be split into 3 gems

- evertils-common - https://github.com/aapis/evertils-common
- evertils-client
- evertils-server

Common will be the glue library that connects to Evernote, C & S will require it and use it .  Client and Server will perform similar functions (generate notes, etc) but will be configured in different ways.  The current Evertils project will become evertils-client, with evertils-server being a fork starting at v0.3.0 and evertils-common is an entirely new project.

Client

- CRUD notes
- Includes both binary and library options so you can use it in other projects
- Includes test suite

Server

- CRUD notes
- Output should not be formatted, remove any calls to Notify.bubble (terminal output only)
- Binary option only
- Includes test suite

Common

- The Evernote API wrapper library, this should be split out from the Evertils project and moved to it's own repo/gem so it can be updated independently
- Should be refactored, it's kind of a mess right now
- Library option only (no CLI binary) for easy inclusion in other projects
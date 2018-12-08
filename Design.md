# Overview
## Goals
- be drop-in replacement for servatrice
  - require no modifications in the client
  - from the clients perspective, should behave the same as servatrice wherever possible
  - speak the [existing client-server protocol](https://github.com/Cockatrice/Cockatrice/wiki/Client-server-protocol)
- support a server-side plugin system
  - allow for cool features like deck validation and rules enforcement
  - should be easy to write
    - maybe use an embedded lang or dsl?
- support server distribution
  - allow for low-latency games across regions
  - shared database
    - need to evaluate pros/cons of database sharing methods
  - allow nodes to declare supported features/plugins
    - plugins won't need to be consistent across nodes
    - nodes delegate unknown tasks to capable peers

## Milestones

- servatrice feature parity (1.0 release)
  - clients can connect
  - server sends server info
  - client can join rooms
  - clients can send chat messages to one another
  - possible to start and connect to a game
  - all game actions are implemented
  - possible to store/retrieve decks on the server
  - client can register an account
  - client can add/remove buddies and ignored users
  - accounts can be assigned roles
  - client can request a password reset
  - registration can require email verification
  - game replays are implemented
    - this will be a tricky one, since as i understand it replays rely on recording and playing back protobuf commands; our internal representation of these will necessarily be different from the client's
- future plans
  - TODO: evaluate difficulty and priority of these once we reach 1.0

# Supervision Tree

<!-- ├ ─ └ │ -->
```
Basilisk.Supervisor
├─ Basilisk.Repo
├─ Basilisk.Socket
│  ├─ Basilisk.Socket.Handler
│  └─ ...
├─ Basilisk.Room
│  ├─ Basilisk.Room.Worker
│  └─ ...
├─ Basilisk.Client
│  ├─ Basilisk.Client.Worker
│  └─ ...
... TODO
```

# Module Responsibility

## `Basilisk`
Has version info baked in at compilation time, as well as housing some config info

## `Basilisk.Repo`
Responsible for managing all database communication via `ecto`

## `Basilisk.Socket`
A `:ranch` supervisor to handle incoming connections

## `Basilisk.Socket.Handler`
A worker module designed to decode incoming protobuf messages and convert them to internal server actions
# KodeoTask Back End

Server for KodeoTask, a collaborative task manager. Written in plain Java (no framework): a multithreaded TCP server that speaks HTTP/REST, a UDP server for real-time notifications, and MySQL through JDBC. Front end: [KodeoTask](https://github.com/raymondragonn/KodeoTask).

**Category:** Academic · University course project
**Status:** Prototype
**Stack:** Java 17 · Sockets (TCP `ServerSocket`, UDP `DatagramSocket`) · MySQL 8 · JDBC

## Features

- REST API over a raw TCP socket, one thread per client (cached thread pool), with CORS headers
- Register and log in with SHA-256 + salt password hashing and self-issued tokens
- Task CRUD with status (`PENDING`, `IN_PROGRESS`, `COMPLETED`) and multiple assigned users
- UDP notifications (`task_created`, `task_updated`, `task_deleted`) to registered users
- Console TCP and UDP clients (including a broadcast client) to demo the CRUD and notifications
- Hand-written JSON parser, no external libraries besides the MySQL driver

## Architecture

```
┌─────────────────┐         ┌─────────────────┐
│   TCP server    │         │   UDP server    │
│   port 8081     │◄───────►│   port 8082     │
│  REST API, auth │         │  notifications  │
│  task CRUD      │         │  registration   │
└────────┬────────┘         └─────────────────┘
         │
         ▼
┌─────────────────┐
│ MySQL (JDBC)    │
│ users, tasks    │
└─────────────────┘
```

## Getting started

Prerequisites: Java 17+ and MySQL 8+.

1. Create the database:
   ```bash
   mysql -u root -p < sql/init.sql
   ```
   `sql/add_task_assignments_table.sql` adds the task assignments table to an existing database.
2. Set the MySQL user and password in `src/main/java/com/kodeotask/config/DatabaseConfig.java`.
3. Compile (downloads the MySQL connector into `lib/` if missing):
   ```bash
   ./compile.sh
   ```
4. Run:
   ```bash
   ./run-server.sh [tcpPort] [udpPort]                # TCP + UDP server (8081 / 8082)
   ./run-tcp-client.sh [host] [port]                  # console TCP client
   ./run-udp-client.sh                                # console UDP client
   ./run-udp-broadcast-client.sh [host] [udp] [tcp]   # registers users and listens to all notifications
   ./run-udp-server.sh [udpPort]                      # UDP server only
   ```

## API (TCP server)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Log in |
| GET | `/api/users` | List users (token required) |
| GET | `/api/tasks` | List the user's tasks |
| GET | `/api/tasks/{id}` | Get a task |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

Task routes require `Authorization: Bearer <token>`.

### UDP protocol

| Command | Description |
|---------|-------------|
| `REGISTER:userId` | Subscribe to notifications |
| `UNREGISTER:userId` | Unsubscribe |
| `PING` | Check the connection |

## Project structure

```
src/main/java/com/kodeotask/
  config/    DatabaseConfig (JDBC connection)
  model/     User, Task, TaskStatus
  dao/       UserDAO, TaskDAO
  service/   AuthService, TaskService
  util/      PasswordUtil, TokenUtil, JsonUtil
  server/    TCPServer, TCPClientHandler, UDPServer
  client/    TCPClient, UDPClient, UDPBroadcastClient
sql/         init.sql and migrations
```

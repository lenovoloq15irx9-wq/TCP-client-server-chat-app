# TCP Client-Server Chat Application

A simple TCP client-server chat application built in **C** using Linux socket programming and TCP/IP.

## Features

* TCP-based client-server communication
* Real-time bidirectional messaging
* Socket creation and connection handling
* Error handling for socket operations
* Graceful connection termination using `Bye`

## Technologies

* **C**
* **TCP/IP**
* **Linux/POSIX Socket API**

## How to Run

### 1. Compile the programs

```bash
gcc server.c -o server
gcc client.c -o client
```

### 2. Start the server

```bash
./server 5000
```

### 3. Start the client

Open another terminal and run:

```bash
./client 127.0.0.1 5000
```

Replace `127.0.0.1` with the server's IP address when connecting from another machine.

## Socket Workflow

```text
Server                         Client
  |                              |
  |<------ Connection ----------|
  |                              |
  |<---- Messages / Replies --->|
  |                              |
  |<--------- "Bye" ------------|
  |                              |
  |------ Close Connection ----->|
```

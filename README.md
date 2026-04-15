# Distributed Chat System (C++ | Winsock)

## Overview
This project is a distributed chat system built in C++ using the Winsock API. It simulates how real-world messaging systems work by using multiple servers, a load balancer, and a central broker to handle communication and user management.

Instead of a single server handling everything, this system distributes users across multiple servers while still allowing them to communicate seamlessly.

---

## How It Works

The system is made up of four main components:

- **Client** → connects to the system and sends messages  
- **Load Balancer** → assigns clients to servers  
- **Chat Servers** → handle users and chat rooms  
- **Broker** → synchronizes messages and manages global usernames  

### Flow

Client → Load Balancer → Server → Broker → All Servers → Clients

---

## Features

- Multiple servers running simultaneously  
- Load balancing using round-robin strategy  
- Global username uniqueness (no duplicates across servers)  
- Room-based messaging  
- Real-time communication  
- Multi-client support using threads  
- Custom communication protocol  

---

## Project Structure


broker.cpp
server.cpp
load_balancer.cpp
client.cpp


---

## How to Compile

Make sure you are using MinGW or any Windows-compatible g++ compiler.

```
g++ broker.cpp -o broker -lws2_32
g++ server.cpp -o server1 -lws2_32
g++ server.cpp -o server2 -lws2_32
g++ load_balancer.cpp -o lb -lws2_32
g++ client.cpp -o client -lws2_32
```

Before compiling `server2`, change the port in the code:

#define PORT 8082


---

## How to Run

Run everything in this exact order:

1. Start the broker

broker.exe


2. Start servers (in separate terminals)

server1.exe
server2.exe


3. Start load balancer

lb.exe


4. Run clients

client.exe


---

## How to Use

1. Enter a username (must be unique)
2. Enter a room name
3. Start chatting
4. Type `exit` to leave

---

## Protocol

Client → Server:

JOIN:<username>
ROOM:<room_name>
MSG:<message>
EXIT


Server → Broker:

USER_JOIN:<username>
USER_LEAVE:<username>
ROOM:<room>|<message>


Broker → Server:

USER_OK:<username>
USER_EXISTS:<username>
ROOM:<room>|<message>


---

## What This Project Demonstrates

- Basics of distributed systems  
- Load balancing concepts  
- Pub/Sub messaging model  
- Handling shared state across servers  
- Multi-threaded server design  
- Designing a simple communication protocol  

---

## Limitations

This is a learning project, so a few things are intentionally simplified:

- No message persistence (data is lost on restart)  
- Broker is a single point of failure  
- No guaranteed message ordering  
- No reconnection or fault handling  
- No security/authentication  

---

## Future Improvements

- Add message storage (file or database)  
- Improve fault tolerance  
- Replace busy-wait with better synchronization  
- Add authentication system  
- Scale broker (or replace with something like Redis/Kafka)  

---
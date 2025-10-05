# Real-Time Live Chat

A simple **real-time web chat application** built with **Rust (WebAssembly)** on the client side and **TypeScript (Node.js)** on the server side.  
The app allows multiple users to chat together in real time through **WebSockets** — no page reloads needed.

---

## Features

- Choose an **avatar** and **nickname** when joining  
- See messages instantly from all connected users  
- Real-time updates using **WebSocket connections**  
- Written in **Rust (compiled to WebAssembly)** for the client  
- **TypeScript/Node.js** backend managing chat sessions  

---

## Setup & Run

### 1. Clone and install dependencies

```bash
git clone <repo_url>
cd RealTimeChat
```

### 2. Start the server

```bash
cd server
npm install
npm run start
```

This launches the WebSocket server (by default on `localhost:3000`).

### 3. Build and run the client

```bash
cd ../client
npm install
npm run start
```

This starts the development server (usually on `localhost:8080`).

## Usage

1. Open the client in your browser (e.g. http://localhost:8080)
2. Choose an **avatar** and **username**
3. Start chatting!

To test real-time messaging:
- Open a second browser tab or window
- Choose a different name and avatar
- Send a message — it appears instantly in both chat windows

This live update is powered by WebSockets between the server and all connected clients.

## Notes
- The client compiles Rust code into WebAssembly for fast browser-side execution.
- The server manages connected users and broadcasts messages over WebSockets.
- No database is used — all messages are transient and exist in memory during the session.
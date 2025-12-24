# Realtime Chatrooms (WebSocket + Nginx + MySQL)

A small Node.js WebSocket server with channel support, online user lists, rate limiting, and MySQL-backed message history. Static frontend is served by Express, and Nginx can forward WebSocket traffic.

## Features

- WebSocket real-time chat with `room1`, `room2`, `room3`
- Join/leave system events and live online roster per channel
- MySQL persistence for history (latest records fetched on join)
- Simple rate limit per connection (`MESSAGE_RATE_LIMIT_MS`)
- Frontend UI with history, online list, and basic status toasts
- Nginx-ready `/ws` endpoint with upgrade headers

## Prerequisites (Linux-ready)

- Node.js 18+ (tested with 18/20)
- MySQL 8 (or compatible) reachable from the server
- Nginx if you want reverse proxying

## Setup

1. Install dependencies

```bash
npm install
```

2. Configure environment

```bash
cp .env.example .env
# edit DB_* and PORT as needed
```

3. Prepare MySQL

- Create database/user:

```sql
CREATE DATABASE chat_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'chat_user'@'%' IDENTIFIED BY 'change_me';
GRANT ALL ON chat_app.* TO 'chat_user'@'%';
FLUSH PRIVILEGES;
```

- The server will auto-create the `messages` table on startup, but you can also run `db/schema.sql`.

4. Run

```bash
npm start
# or during development
npm run dev
```
Visit `http://localhost:3000` and connect. WebSocket endpoint is `ws://localhost:3000/ws`.

## Environment variables

See `.env.example`:

- `PORT`: HTTP/WebSocket port (default 3000)
- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
- `MESSAGE_HISTORY_LIMIT`: messages fetched on join (per channel)
- `MESSAGE_RATE_LIMIT_MS`: min interval between messages per connection
- `ALLOWED_ORIGINS`: comma-separated origins for WebSocket `Origin` check (`*` to allow all)

## Nginx (WebSocket forwarding)

Example `config/nginx-chat.conf` snippet:

```nginx
upstream chat_backend {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name your.domain.com;

    location / {
        proxy_pass http://chat_backend;
    }

    location /ws {
        proxy_pass http://chat_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Reload Nginx after placing the file and adding it to `sites-enabled`.

## Message format (WebSocket JSON)

- Client → Server
  - `{ "type": "join", "username": "alice", "channel": "room1" }`

  - `{ "type": "chat", "content": "hello" }`
- Server → Client
  - History: `{ "type": "history", "channel": "room1", "messages": [ { username, content, createdAt } ] }`
  - Chat: `{ "type": "chat", "channel", "username", "content", "createdAt" }`
  - System: `{ "type": "system", "channel", "message" }`
  - Users: `{ "type": "users", "channel", "users": ["alice", "bob"] }`
  - Error: `{ "type": "error", "message": "..." }`

## Notes

- History retrieval is limited by `MESSAGE_HISTORY_LIMIT` (default 50).
- Basic spam control: messages faster than `MESSAGE_RATE_LIMIT_MS` are rejected per connection.
- Channels are fixed to `room1`, `room2`, `room3` for simplicity; adjust `CHANNELS` in `src/server.js` if needed.

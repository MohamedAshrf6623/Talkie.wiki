# ⚡ WebSocket Events

Talkie relies on heavily optimized WebSocket communication via Socket.IO for real-time updates.

## `/chat` Namespace

The `/chat` namespace handles the core messaging and presence events.

| Event | Direction | Description |
|-------|-----------|-------------|
| `server:join` | Client → Server | Join a server room |
| `channel:join` | Client → Server | Join a channel room |
| `dm:join` | Client → Server | Join a DM room |
| `typing:start` | Bidirectional | Typing indicator started |
| `typing:stop` | Bidirectional | Typing indicator stopped |
| `presence:set` | Client → Server | Set user status (online, idle, dnd, offline) |
| `presence:heartbeat` | Client → Server | Keep presence alive |
| `message:created` | Server → Client | New message broadcast |
| `message:updated` | Server → Client | Message edit broadcast |
| `message:deleted` | Server → Client | Message deletion broadcast |
| `message:deletedForEveryone` | Server → Client | "Delete for everyone" broadcast |
| `reaction:added` | Server → Client | Reaction added broadcast |
| `reaction:removed` | Server → Client | Reaction removed broadcast |
| `presence:update` | Server → Client | User status change broadcast |
| `channel:updated` | Server → Client | Unread indicator update |

## `/notifications` Namespace

The `/notifications` namespace handles pushing system and user notifications.

| Event | Direction | Description |
|-------|-----------|-------------|
| `notification:recieved` | Server → Client | New notification push |
| `notification:cleared` | Server → Client | Notification dismissed |

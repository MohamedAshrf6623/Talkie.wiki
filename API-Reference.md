# 📡 API Reference

This page documents the REST API endpoints provided by the NestJS backend.

## Auth Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/signup` | Register a new user |
| `POST` | `/auth/login` | Login with email/password |
| `POST` | `/auth/refresh` | Refresh access token |
| `POST` | `/auth/logout` | Invalidate session |
| `GET` | `/auth/profile` | Get current user profile |
| `GET` | `/auth/google` | Initiate Google OAuth |
| `GET` | `/auth/google/callback` | OAuth callback handler |
| `POST` | `/auth/tfa/initiate` | Start 2FA setup (returns QR URI) |
| `POST` | `/auth/tfa/enable` | Confirm and enable 2FA |
| `POST` | `/auth/tfa/disable` | Disable 2FA |
| `POST` | `/auth/tfa/verify` | Verify 2FA during login |

## Servers

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/servers` | Create a server |
| `GET` | `/servers` | List all servers |
| `GET` | `/servers/mine/:userId` | Get user's servers |
| `GET` | `/servers/discovery/public` | Discover public servers |
| `POST` | `/servers/join` | Join via invite |
| `DELETE` | `/servers/:id/leave/:userId` | Leave a server |

## Channels & Messages

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/channels` | Create a channel |
| `GET` | `/channels/server/:serverId/visible/:userId` | List visible channels |
| `POST` | `/messages` | Send a message |
| `POST` | `/messages/upload` | Upload file attachment |
| `GET` | `/messages/channel/:channelId` | Get channel messages |
| `GET` | `/messages/:id/thread` | Get message thread |
| `POST` | `/messages/:id/reactions` | Add reaction |
| `GET` | `/messages/search/query` | Search messages |



# Discord Clone Routes

## HTML

- **Wildcard Path**: `GET "*path"` - Directs to the frontend index of static pages. Serves as a catch-all for unrecognized routes, letting your React app handle them.

## API Endpoints (Backend)

### Session

- `GET /api/session`: **Show Session** - Retrieve information about the current session.
- `POST /api/session`: **Create Session** - Start a new session, typically used for user logins.
- `DELETE /api/session`: **Destroy Session** - End the current session, typically used for user logouts.

### Users

- `POST /api/users`: **Create User** - Register a new user.
- `GET /api/users/:id`: **Show User** - Retrieve information for a specific user.
- `PATCH /api/users/:id`: **Update User** - Update a user's information.

### Servers

- `GET /api/servers`: **Index Servers** - List all servers.
- `POST /api/servers`: **Create Server** - Create a new server.
- `DELETE /api/servers/:server_id`: **Delete Server** - Delete a specific server.
- `PATCH /api/servers/:server_id`: **Update Server** - Update a specific server's information.

#### Channels of a Server

- `GET /api/servers/:server_id/channels`: **Index Channels** - List all channels in a server.

#### Memberships of a Server

- `GET /api/servers/:server_id/memberships`: **Index Memberships** - List all memberships in a server.

### Channels

- `POST /api/channels`: **Create Channel** - Create a new channel.
- `DELETE /api/channels/:channel_id`: **Delete Channel** - Delete a specific channel.
- `PATCH /api/channels/:channel_id`: **Update Channel** - Update a specific channel's information.

#### Messages of a Channel

- `GET /api/channels/:channel_id/messages`: **Index Messages** - List all messages in a channel.

### Messages

- `POST /api/messages`: **Create Message** - Send a new message.
- `DELETE /api/messages/:message_id`: **Delete Message** - Delete a specific message.
- `PATCH /api/messages/:message_id`: **Update Message** - Edit a specific message.

### Friends

- `GET /api/friends`: **Index Friends** - List all friends.
- `DELETE /api/friends/:friend_id`: **Delete Friend** - Remove a friend.

### Friend Requests

- `GET /api/friend_requests`: **Index Friend Requests** - List all friend requests.
- `POST /api/friend_requests`: **Create Friend Request** - Send a new friend request.
- `DELETE /api/friend_requests/:request_id`: **Delete Friend Request** - Delete a friend request.
- `PATCH /api/friend_requests/:request_id`: **Update Friend Request** - Edit a friend request.

### Memberships

- `POST /api/memberships`: **Create Membership** - Add a new membership.
- `DELETE /api/memberships/:membership_id`: **Delete Membership** - Remove a membership.

---
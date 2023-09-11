# API Endpoints
## Users

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /users   | Returns a list of all users. |
| GET    | /users/:id | Returns a specific user. |
| POST   | /users   | Creates a new user. |
| PUT    | /users/:id | Updates a specific user. |
| DELETE | /users/:id | Deletes a specific user. |

## Servers

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /servers | Returns a list of all servers. |
| GET    | /servers/:id | Returns a specific server. |
| POST   | /servers | Creates a new server. |
| PUT    | /servers/:id | Updates a specific server. |
| DELETE | /servers/:id | Deletes a specific server. |

## Memberships

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /servers/:id/memberships | Returns a list of all memberships for a specific server. |
| GET    | /servers/:id/memberships/:id | Returns a specific membership for a specific server. |
| POST   | /servers/:id/memberships | Creates a new membership for a specific server. |
| PUT    | /servers/:id/memberships/:id | Updates a specific membership for a specific server. |
| DELETE | /servers/:id/memberships/:id | Deletes a specific membership for a specific server. |

## Channels

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /servers/:id/channels | Returns a list of all channels for a specific server. |
| GET    | /servers/:id/channels/:id | Returns a specific channel for a specific server. |
| POST   | /servers/:id/channels | Creates a new channel for a specific server. |
| PUT    | /servers/:id/channels/:id | Updates a specific channel for a specific server. |
| DELETE | /servers/:id/channels/:id | Deletes a specific channel for a specific server. |

## Messages

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /channels/:id/messages | Returns a list of all messages for a specific channel. |
| GET    | /channels/:id/messages/:id | Returns a specific message for a specific channel. |
| POST   | /channels/:id/messages | Creates a new message for a specific channel. |
| PUT    | /channels/:id/messages/:id | Updates a specific message for a specific channel. |
| DELETE | /channels/:id/messages/:id | Deletes a specific message for a specific channel. |

## Friends

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /users/:id/friends | Returns a list of all friends for a specific user. |
| GET    | /users/:id/friends/:id | Returns a specific friend for a specific user. |
| POST   | /users/:id/friends | Creates a new friend for a specific user. |
| PUT    | /users/:id/friends/:id | Updates a specific friend for a specific user. |
| DELETE | /users/:id/friends/:id | Deletes a specific friend for a specific user. |

## Friend Requests

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /users/:id/friend_requests | Returns a list of all friend requests for a specific user. |
| GET    | /users/:id/friend_requests/:id | Returns a specific friend request for a specific user. |
| POST   | /users/:id/friend_requests | Creates a new friend request for a specific user. |
| PUT    | /users/:id/friend_requests/:id | Updates a specific friend request for a specific user. |
| DELETE | /users/:id/friend_requests/:id | Deletes a specific friend request for a specific user. |
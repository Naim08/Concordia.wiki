## Authentication and Account Management:

* `/register`: Registration page for new users.
* `/login`: Login page for existing users.
* `/profile`: User profile page, possibly with sub-routes like /profile/edit.

## Dashboard and Main Chat Interface:

* `/dashboard`: Main dashboard displaying user's servers, channels, and active chat.
* `/servers/:serverId`: Specific server view.
* `/servers/:serverId/channels/:channelId`: Specific channel within a server.
* `/directMessages/:userId`: Direct messaging interface for chatting with individual users.

## Server and Channel Management:

* `/createServer`: Page to create a new server.
* `/servers/:serverId/edit`: Edit details of a specific server.
* `/servers/:serverId/createChannel`: Page to create a new channel in a server.
* `/servers/:serverId/channels/:channelId/edit`: Edit details of a specific channel.

## Friendship Management:

* `/friends`: List of user's friends.
* `/friendRequests`: List of pending friend requests.

## Search and Discoverability:

* `/search`: General search page to find servers, channels, or users.

## Notifications Endpoints:

* `/notifications`: View user's notifications.
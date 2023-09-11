## Authentication and Account Management:

* `/register:` Registration page for new users.
* `/login:` Login page for existing users.
* `/profile:` User profile page, possibly with sub-routes like /profile/edit.

## Dashboard and Main Chat Interface:

* `/dashboard`: Main dashboard displaying user's servers, channels, and active chat.
* `/servers/:server_id`: Specific server view.
* `/servers/:server_id/channels/:channel_id`: Specific channel within a server.
* `/direct-messages/:user_id`: Direct messaging interface for chatting with individual users.

## Server and Channel Management:

* `/create-server`: Page to create a new server.
* `/servers/:server_id/edit`: Edit details of a specific server.
* `/servers/:server_id/create-channel`: Page to create a new channel in a server.
* `/servers/:server_id/channels/:channel_id/edit`: Edit details of a specific channel.

## Friendship Management:

* `/friends`: List of user's friends.
* `/friend-requests`: List of pending friend requests.

## Search and Discoverability:

* `/search`: General search page to find servers, channels, or users.

## Notifications Endpoints:

* `/notifications`: View user's notifications.
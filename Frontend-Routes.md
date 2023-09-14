# Discord Clone Frontend Routes (React App)

---

### `/login`
**Component:** `LoginFormPage`
**Description:** Displays the login form for users to enter their credentials and access the platform.

---

### `/signup`
**Component:** `SignupFormPage`
**Description:** Displays the sign-up form for new users to create an account on the platform.

---

### `/home`
**Components:**
- `ServerBar`
- `ServerListIcon`
- `MainSideBar`
- `Conversations`
- `CurrentUserDisplay`
- `FriendsDisplay`
- `FriendsNavBar`
- `FriendsAdd`
- `FriendsBlocked`
- `FriendsAll`
  - `FriendListItem`
- `FriendsOnline`
  - `FriendListItem`
- `FriendsPending`
  - `FriendListItem`
**Description:** The main landing page after login, showing the server bar, user's list of friends, conversations, and other essential navigation elements.

---

### `/server/:serverId`
**Components:**
- `ServerBar`
- `ServerListItem`
- `MainSideBar`
- `ChannelList`
  - `ChannelListItem`
- `CurrentUserMenu`
**Description:** Shows the specific server's channels, current user menu, and allows navigation between channels. The server is identified by its unique `serverId`.

---

### `/server/:serverId/:channelId`
**Components:**
- `ServerBar`
- `ServerListItem`
- `MainSideBar`
- `ChannelList`
  - `ChannelListItem`
- `CurrentUserMenu`
- `MessageDisplay`
- `MessageNavBar`
- `MemberList`
  - `MemberListItem`
- `MessageList`
  - `MessageListItem`
**Description:** Displays a detailed view of a specific channel within a server. Users can see messages, a list of members, and participate in the conversation. Both the server and the channel are identified by their unique IDs (`serverId` and `channelId`, respectively).

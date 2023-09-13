```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'johnDoe',
        email: 'john@example.com',
        avatarUrl: 'https://example.com/avatar1.png',
      },
      // ... Other users
    },
    servers: {
      5: {
        id: 5,
        name: 'MyServer',
        ownerId: 1,
      },
      // ... Other servers
    },
    channels: {
      10: {
        id: 10,
        name: 'general-chat',
        serverId: 5,
      },
      // ... Other channels
    },
    messages: {
      100: {
        id: 100,
        content: 'Hello there!',
        authorId: 1,
        channelId: 10,
        timestamp: '2023-09-10T12:00:00Z',
      },
      // ... Other messages
    },
    directMessages: {
      150: {
        id: 150,
        content: 'Hi, are you online?',
        senderId: 1,
        receiverId: 2,
        timestamp: '2023-09-10T12:05:00Z',
      },
      // ... Other direct messages
    },
    reactions: {
      200: {
        id: 200,
        type: 'thumb-up',
        userId: 1,
        messageId: 100,
      },
      // ... Other reactions
    },
  },
  session: {
    currentUserId: 1,
    token: 'some_secure_token',
  },
  errors: {
    session: ['Invalid email or password'],
    // ... Other errors
  },
  ui: {
    modal: 'SIGNUP_MODAL',
    // ... Other UI states
  },
}
```
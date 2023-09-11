```javascript
{
    // User related data
    currentUser: {
        id: 123,
        email: 'user@example.com',
        username: 'sampleUser',
        profile_picture_url: 'url_to_image',
        online_status: 'online',
        custom_status: 'Working on a project'
    },
    sessionToken: 'random_token_string',

    // Servers data
    servers: {
        byId: {
            '1': {
                id: 1,
                name: 'Sample Server 1',
                owner_id: 123,
                picture_url: 'url_to_image'
            },
            '2': {
                id: 2,
                name: 'Sample Server 2',
                owner_id: 456,
                picture_url: 'url_to_image_2'
            }
            // ... other servers
        },
        allIds: [1, 2]
    },

    // Channels data
    channels: {
        byId: {
            '1': {
                id: 1,
                server_id: 1,
                name: 'general',
                channel_type: 'text',
                description: 'General chat'
            },
            '2': {
                id: 2,
                server_id: 1,
                name: 'announcements',
                channel_type: 'text',
                description: 'Official announcements'
            }
            // ... other channels
        },
        allIds: [1, 2]
    },

    // Messages data
    messages: {
        byId: {
            '1': {
                id: 1,
                body: 'Hello, World!',
                channel_id: 1,
                author_id: 123,
                created_at: '2023-09-11T12:00:00Z'
            },
            '2': {
                id: 2,
                body: 'Hello back!',
                channel_id: 1,
                author_id: 456,
                created_at: '2023-09-11T12:05:00Z'
            }
            // ... other messages
        },
        allIds: [1, 2]
    },

    // Direct Messages data
    directMessages: {
        byId: {
            '1': {
                id: 1,
                body: 'Hey there!',
                receiver_id: 456,
                sender_id: 123,
                created_at: '2023-09-11T12:10:00Z'
            }
            // ... other direct messages
        },
        allIds: [1]
    },

    // App UI state (not related to backend, just for UI/UX)
    ui: {
        isModalOpen: false,
        activeServerId: 1,
        activeChannelId: 1,
        loading: false,
        error: null
    }
}
```

# PostgreSQL Database Schema for Discord Clone

## **users**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| username          | string    | not null                                         |
| password_digest   | string    | not null                                         |
| session_token     | string    | not null                                         |
| email             | string    | not null                                         |
| profile_picture   | string    |                                                  |
| status            | string    |                                                  |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |
| color             | string    |                                                  |

**Indexes**
  - `email` (unique)
  - `session_token` (unique)
  - `username` (unique)


  ## Associations
```ruby
has_many :active_storage_attachments, as: :record
has_many :messages, foreign_key: 'author_id'
has_many :servers, foreign_key: 'owner_id'
has_many :subscriptions, foreign_key: 'subscriber_id'
has_many :subscribed_servers, through: :subscriptions, source: :server
has_many :private_chats_as_user_1, class_name: 'PrivateChat', foreign_key: 'user_1_id'
has_many :private_chats_as_user_2, class_name: 'PrivateChat', foreign_key: 'user_2_id'
has_many :friendships_as_friender, class_name: 'Friend', foreign_key: 'friender_id'
has_many :friendships_as_friendee, class_name: 'Friend', foreign_key: 'friendee_id'
```

## **channels**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| channel_name      | string    | not null                                         |
| server_id         | bigint    | not null                                         |
| category_name     | string    |                                                  |
| description       | string    |                                                  |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |

**Indexes**
  - `category_name`
  - `server_id`

**Foreign Keys**
  - `server_id` references `servers`

### Associations
```ruby
belongs_to :server
has_many :messages
```

## **friends**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| friender_id       | bigint    | not null                                         |
| friendee_id       | bigint    | not null                                         |
| status            | string    | not null                                         |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |

**Indexes**
  - `friendee_id`
  - `[friender_id, friendee_id]` (unique)
  - `friender_id`

**Foreign Keys**
  - `friender_id` references `users`
  - `friendee_id` references `users`

### Associations
```ruby
belongs_to :friender, class_name: 'User'
belongs_to :friendee, class_name: 'User'
```

## **messages**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| author_id         | bigint    | not null                                         |
| channel_id        | bigint    | not null                                         |
| body              | text      |                                                  |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |

**Indexes**
  - `author_id`
  - `channel_id`

**Foreign Keys**
  - `author_id` references `users`
  - `channel_id` references `channels`

### Associations
```ruby
belongs_to :author, class_name: 'User'
belongs_to :channel
```
## **private_chats**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| user_1_id         | bigint    | not null                                         |
| user_2_id         | bigint    | not null                                         |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |

**Indexes**
  - `[user_1_id, user_2_id]` (unique)
  - `user_1_id`
  - `user_2_id`

**Foreign Keys**
  - `user_1_id` references `users`
  - `user_2_id` references `users`

### Associations
```ruby
belongs_to :user_1, class_name: 'User'
belongs_to :user_2, class_name: 'User'
```
## **servers**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| server_name       | string    | not null                                         |
| owner_id          | bigint    | not null                                         |
| server_image      | string    |                                                  |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |

**Indexes**
  - `owner_id`
  - `server_name`

**Foreign Keys**
    - `owner_id` references `users`

### Associations
```ruby
belongs_to :owner, class_name: 'User'
has_many :channels
has_many :subscriptions
has_many :subscribers, through: :subscriptions, source: :subscriber
```
## **subscriptions**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| subscriber_id     | bigint    | not null                                         |
| server_id         | bigint    | not null                                         |
| created_at        | datetime  | not null                                         |
| updated_at        | datetime  | not null                                         |

**Indexes**
  - `server_id`
  - `[subscriber_id, server_id]` (unique)
  - `subscriber_id`

**Foreign Keys**
  - `subscriber_id` references `users`
  - `server_id` references `servers`

### Associations
```ruby
belongs_to :subscriber, class_name: 'User'
belongs_to :server
```

## **active_storage_attachments**
| column name    | data type | details                                          |
|----------------|-----------|--------------------------------------------------|
| id             | bigint    | not null, primary key, indexed, unique           |
| name           | string    | not null                                         |
| record_type    | string    | not null                                         |
| record_id      | bigint    | not null                                         |
| blob_id        | bigint    | not null                                         |
| created_at     | datetime  | not null                                         |

**Indexes**
  - `blob_id`
  - `[record_type, record_id, name, blob_id]` (unique)

**Foreign Keys**
  - `blob_id` references `active_storage_blobs`

### Associations
```ruby
belongs_to :blob, class_name: 'ActiveStorageBlob', foreign_key: 'blob_id'
belongs_to :record, polymorphic: true
```

## **active_storage_blobs**
| column name     | data type | details                                          |
|-----------------|-----------|--------------------------------------------------|
| id              | bigint    | not null, primary key, indexed, unique           |
| key             | string    | not null                                         |
| filename        | string    | not null                                         |
| content_type    | string    |                                                  |
| metadata        | text      |                                                  |
| service_name    | string    | not null                                         |
| byte_size       | bigint    | not null                                         |
| checksum        | string    |                                                  |
| created_at      | datetime  | not null                                         |

**Indexes**
  - `key` (unique)

### Associations
```ruby
has_many :active_storage_attachments, foreign_key: 'blob_id'
has_many :active_storage_variant_records, foreign_key: 'blob_id'
```
## **active_storage_variant_records**
| column name       | data type | details                                          |
|-------------------|-----------|--------------------------------------------------|
| id                | bigint    | not null, primary key, indexed, unique           |
| blob_id           | bigint    | not null                                         |
| variation_digest  | string    | not null                                         |

**Indexes**
  - `blob_id, variation_digest` (unique)

**Foreign Keys**
  - `blob_id` references `active_storage_blobs`

### Associations
```ruby
belongs_to :blob, class_name: 'ActiveStorageBlob', foreign_key: 'blob_id'
```

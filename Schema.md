# PostgreSQL Database Schema for Discord Clone


## `active_storage_attachments`

| Column Name | Data Type | Details |
|---|---|---|
| `name` | string | not null |
| `record_type` | string | not null |
| `record_id` | bigint | not null, indexed |
| `blob_id` | bigint | not null, indexed |
| `created_at` | datetime | not null |

- **Associations**:
  - `belongs_to :blob, class_name: 'ActiveStorageBlob'`
- **Indexes**:
  - `blob_id`
- **Foreign key**:
    - `blob_id` references `active_storage_blobs`

---

## `active_storage_blobs`

| Column Name | Data Type | Details |
|---|---|---|
| `key` | string | not null, unique |
| `filename` | string | not null |
| `content_type` | string |  |
| `metadata` | text |  |
| `service_name` | string | not null |
| `byte_size` | bigint | not null |
| `checksum` | string |  |
| `created_at` | datetime | not null |

- **Associations**:
  - `has_many :attachments, class_name: 'ActiveStorageAttachment'`
  - `has_many :variant_records, class_name: 'ActiveStorageVariantRecord'`
- **Indexes**:
  - `key`

---

## `channels`

| Column Name | Data Type | Details |
|---|---|---|
| `name` | string | not null |
| `server_id` | bigint | not null, indexed |
| `channel_type` | string | not null, default: "text" |
| `description` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- **Associations**:
  - `belongs_to :server`
  - `has_many :messages`
- **Indexes**:
  - `server_id`
- **Foreign key**:
    - `server_id` references `servers`

---

## `friend_requests`

| Column Name | Data Type | Details |
|---|---|---|
| `sender_id` | bigint | not null, indexed |
| `receiver_id` | bigint | not null, indexed |
| `status` | string | not null, default: "pending" |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- **Associations**:
  - `belongs_to :sender, class_name: 'User'`
  - `belongs_to :receiver, class_name: 'User'`
- **Indexes**:
  - `sender_id`
  - `receiver_id`
- **Foreign keys**:
  - `sender_id` references `users`
  - `receiver_id` references `users`

---

## `friends`

| Column Name | Data Type | Details |
|---|---|---|
| `user1_id` | bigint | not null, indexed |
| `user2_id` | bigint | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- **Associations**:
  - `belongs_to :user1, class_name: 'User'`
  - `belongs_to :user2, class_name: 'User'`
- **Indexes**:
  - `user1_id, user2_id` (composite index)
  - `user2_id`
- **Foreign keys**:
  - `user1_id` references `users`
  - `user2_id` references `users`

---

## `memberships`

| Column Name | Data Type | Details |
|---|---|---|
| `server_id` | bigint | not null, indexed |
| `member_id` | bigint | not null, indexed |
| `position` | string | not null, default: "member" |
| `nickname` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- **Associations**:
  - `belongs_to :server`
  - `belongs_to :member, class_name: 'User'`
- **Indexes**:
  - `server_id, member_id` (composite index)
  - `member_id`
- **Foreign keys**:
  - `server_id` references `servers`
  - `member_id` references `users`

---

## `messages`

| Column Name | Data Type | Details |
|---|---|---|
| `body` | string | not null |
| `channel_id` | bigint | not null, indexed |
| `author_id` | bigint | not null, indexed |
| `status` | string | not null, default: "original" |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- **Associations**:
  - `belongs_to :channel`
  - `belongs_to :author, class_name: 'User'`
- **Indexes**:
  - `channel_id`
  - `author_id`
- **Foreign keys**:
    - `channel_id` references `channels`
    - `author_id` references `users`

---

## `servers`

| Column Name | Data Type | Details |
|---|---|---|
| `name` | string | not null |
| `owner_id` | bigint | not null, indexed |
| `picture_url` | string |  |
| `invite_link` | string | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `first_channel_id` | bigint |  |

- **Associations**:
  - `belongs_to :owner, class_name: 'User'`
  - `has_many :channels`
- **Indexes**:
  - `owner_id`
  - `invite_link`
- **Foreign key**:
   - `owner_id` references `users`
---

## `users`

| Column Name | Data Type | Details |
|---|---|---|
| `email` | string | not null, unique |
| `username` | string | not null, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique |
| `online_status` | string | not null, default: "Offline" |
| `set_online_status` | string | not null, default: "Online" |
| `custom_status` | string | not null, default: "" |
| `profile_picture_url` | string | not null, default: "" |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- **Associations**:
    - `has_many :active_storage_attachments, as: :record`
    - `has_many :sent_friend_requests, class_name: 'FriendRequest', foreign_key: 'sender_id'`
    - `has_many :received_friend_requests, class_name: 'FriendRequest', foreign_key: 'receiver_id'`
    - `has_many :friends_as_user1, class_name: 'Friend', foreign_key: 'user1_id'`
    - `has_many :friends_as_user2, class_name: 'Friend', foreign_key: 'user2_id'`
    - `has_many :memberships`
    - `has_many :joined_servers, through: :memberships, source: :server`
    - `has_many :owned_servers, class_name: 'Server', foreign_key: 'owner_id'`
    - `has_many :messages, foreign_key: 'author_id'`
- **Indexes**:
  - `email`
  - `username`
  - `session_token`


# Schema 

## Active Storage Attachments

| Column Name | Data Type | Constraints |
|-------------|----------|-------------|
| name        | string   | not null    |
| record_type | string   | not null    |
| record_id   | bigint   | not null    |
| blob_id     | bigint   | not null    |
| created_at  | datetime | not null    |

## Active Storage Blobs

| Column Name    | Data Type | Constraints |
|----------------|----------|-------------|
| key            | string   | not null    |
| filename       | string   | not null    |
| content_type   | string   |             |
| metadata       | text     |             |
| service_name   | string   | not null    |
| byte_size      | bigint   | not null    |
| checksum       | string   |             |
| created_at     | datetime | not null    |

## Active Storage Variant Records

| Column Name      | Data Type | Constraints |
|------------------|----------|-------------|
| blob_id          | bigint   | not null    |
| variation_digest | string   | not null    |

## Channels

| Column Name | Data Type | Constraints |
|-------------|----------|-------------|
| name        | string   | not null    |
| server_id   | bigint   | not null    |
| channel_type| string   | not null    |
| description | string   |             |
| created_at  | datetime | not null    |
| updated_at  | datetime | not null    |

## Friend Requests

| Column Name | Data Type | Constraints |
|-------------|----------|-------------|
| sender_id   | bigint   | not null    |
| receiver_id | bigint   | not null    |
| status      | string   | not null    |
| created_at  | datetime | not null    |
| updated_at  | datetime | not null    |

## Friends

| Column Name | Data Type | Constraints |
|-------------|----------|-------------|
| user1_id    | bigint   | not null    |
| user2_id    | bigint   | not null    |
| created_at  | datetime | not null    |
| updated_at  | datetime | not null    |

## Memberships

| Column Name | Data Type | Constraints |
|-------------|----------|-------------|
| server_id   | bigint   | not null    |
| member_id   | bigint   | not null    |
| position    | string   | not null    |
| nickname    | string   |             |
| created_at  | datetime | not null    |
| updated_at  | datetime | not null    |

## Messages

| Column Name | Data Type | Constraints |
|-------------|----------|-------------|
| body        | string   | not null    |
| channel_id  | bigint   | not null    |
| author_id   | bigint   | not null    |
| status      | string   | not null    |
| created_at  | datetime | not null    |
| updated_at  | datetime | not null    |

## Servers

| Column Name    | Data Type | Constraints |
|----------------|----------|-------------|
| name           | string   | not null    |
| owner_id       | bigint   | not null    |
| picture_url    | string   |             |
| invite_link    | string   | not null    |
| created_at     | datetime | not null    |
| updated_at     | datetime | not null    |
| first_channel_id | bigint   |             |

## Users

| Column Name        | Data Type | Constraints |
|--------------------|----------|-------------|
| email              | string   | not null    |
| username           | string   | not null    |
| password_digest    | string   | not null    |
| session_token      | string   | not null    |
| online_status      | string   | not null    |
| set_online_status  | string   | not null    |
| custom_status      | string   | not null    |
| profile_picture_url| string   | not null    |
| created_at         | datetime | not null    |
| updated_at         | datetime | not null    |

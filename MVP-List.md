
# Core Feature List

Features are: chat/messaging application similar to Discord, with functionalities surrounding media management, friendships, and server channels.

** 1. User Authentication **
 - Secure Password Storage: Use a library like bcrypt to hash passwords before they're stored in the database. This ensures that even if your database is compromised, the attackers won't have direct access to plain-text passwords.
 - Session Management: Use either token-based (e.g., JWT) or session-based authentication (using cookies). Ensure that sessions expire after a specific period of inactivity.
 - Signup & Login Validations: Implement frontend and backend validation for user registration and login forms. Ensure that email formats are valid, passwords meet specific criteria (length, characters, etc.), and that user credentials are unique.

** 2. Heroku Deployment **
 - Environment Configuration: Use environment variables for sensitive data (like database URLs, secret keys, API keys). Heroku provides Config Vars to manage environment variables securely.
 - Database Setup: If using a database, ensure you have provisioned the appropriate database add-ons on Heroku (e.g., Heroku Postgres for PostgreSQL databases). Also, handle migrations and seeding appropriately.

** 3. Production README **
 - Introduction: Start with a brief introduction about your Discord clone, its purpose, and main features.
 - Features Overview: List the primary features of the application. Include screenshots or GIFs showcasing the functionality.
 - Technologies Used: Highlight the technologies, libraries, and frameworks you've used in building your app. This can include your frontend stack, backend stack, database, and any other significant technologies.
 - Setup & Installation: Guide users or developers on how to set up the project locally. This should include steps like cloning the repository, installing dependencies, setting environment variables, and starting the server.
 - Deployment: Include a link to the live app hosted on Heroku or any other platform. Also, provide steps on how others can deploy it on their own.

**4. User Management:**
   - User Registration using email.
   - User Login using email and password.
   - Session management with session tokens.

**5. Messaging:**
   - Send and receive real-time messages to other users
**6. Channels and Servers:**
   - Create a server with a unique name.
   - Server owner management.
   - Create channels within servers, with different types (e.g., text, voice).
   - Send messages within Channels

**7. Memberships:**
   - Join servers and be listed as a member.
   - Leave a server
   - Delete a server

# Bonus Features
**8. Media Management:**
   - Upload files and media.
   - Generate unique keys for each media blob.
   - Create and manage media variants (e.g., resized or compressed versions of images) 

**9. Friendships:**
   - Send and receive friend requests.
   - Accept or decline friend requests.
   - List of friends for each user.
   - Remove or block friends.




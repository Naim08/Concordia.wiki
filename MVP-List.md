
# Core Feature List

Features are: chat/messaging application similar to Discord, with functionalities surrounding media management, friendships, and server channels.

**1. User Authentication (3 days)**
 - Secure Password Storage: Use a library like bcrypt to hash passwords before they're stored in the database. This ensures that even if your database is compromised, the attackers won't have direct access to plain-text passwords.
 - Session Management: Use either token-based (e.g., JWT) or session-based authentication (using cookies). Ensure that sessions expire after a specific period of inactivity.
 - Signup & Login Validations: Implement frontend and backend validation for user registration and login forms. Ensure that email formats are valid, passwords meet specific criteria (length, characters, etc.), and that user credentials are unique.

**2. Heroku Deployment (1 day)**
- Environment Configuration (0.5 day)
- Database Setup (0.5 day)

**3. Production README (0.5 day)**
 - Introduction: Brief introduction about Discord clone, its purpose, and main features.
 - Features Overview: Primary features of the application. Will have screenshots or GIFs showcasing the functionality.
 - Technologies Used: Highlight the technologies, libraries, and frameworks
 - Setup & Installation: Guide users or developers on how to set up the project locally.

**4. Servers - CRUD (2 days)**
- Create and Read (0.75 day)
- Update and Delete (0.75 day)
- UI/UX considerations and testing (0.5 day)

**5. Channels - CRUD (2 days)**
- Create and Read (0.75 day)
- Update and Delete (0.75 day)
- UI/UX considerations and testing (0.5 day)

**6. Messaging in Channels - CRUD (2 days)**
- Create and Read (1 day): Ensuring real-time updates can be challenging.
- Update and Delete (1 day)

**7. Direct Messages - CRUD (2 days)**
- Create and Read (1 day)
- Update and Delete (1 day)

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




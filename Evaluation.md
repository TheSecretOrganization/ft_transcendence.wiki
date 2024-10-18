# Library and tools
* The use of libraries or tools that provide an immediate complete solution for a global feature or a module is prohibited.
* Any direct instruction about the usage (can, must, can’t) of a third party library or tool must be followed.
* The use of a small library or tool that solve a simple and unique task, representing a subcomponent of a global feature or module, is allowed.
* During the evaluation, the team will justify any usage of library or tool that is not explicitly approved by the subject.
* During the evaluation, the evaluator will take her/his responsibility and define if the usage of a specific library or tool is legit (and allowed) or almost solving an entire feature or module (and prohibited).

***

# Mandatory
* SPA, Back and Forward buttons must work.
* Compatible with LTS Google Chrome.
* No unhandled errors and no warnings.
* Single command line to run an autonomous container `docker compose up --build`.
* Local Play: "Both players will use the same keyboard". _**(mouse authorized ?)**_
* Tournament: "This tournament will consist of multiple players who can take turns playing against each other. You have flexibility in how you implement the tournament, but it must clearly display who is playing against whom and the order of the players." "There must be a matchmaking system: the tournament system organize the matchmaking of the participants, and announce the next fight."
* Game : "All players must adhere to the same rules, which includes having identical paddle speed." "While the visual aesthetics can vary, it must still capture the essence of the original Pong".
* Any password stored in your database, if applicable, must be hashed.
* Protection against SQL / XSS Injection.
* Use HTTPS / WSS.
* Form of validation for forms and any user input, in front or backend.
* Protect all API routes.
* Use a strong password hashing algorithm.
* No `.env` file, env variables, API keys, credentials in version control.

***

# Modules

## Web

### Use a Framework as backend - Major
* Use Django for the backend.

### Use a front-end framework or toolkit - Minor
* Use Bootstrap toolkit to build frontend.

### Use a database for the backend and more - Minor
* "The designated database for all DB instances in your project is PostgreSQL". _**(Redis ok for caching ?)**_

***

## User Management

### Standard user management, authentication, users across tournaments - Major
Users can subscribe to the website in a secure way.
* Registered users can log in in a secure way.
* Users can select a unique display name to play the tournaments. _**(unique usename ok ?)**_
* Users can update their information.
* Users can upload an avatar, with a default option if none is provided.
* Users can add others as friends and view their online status. _**(online status done ?)**_
* User profiles display stats, such as wins and losses.
* Each user has a Match History including 1v1 games, dates, and relevant
details, accessible to logged-in users.

### Implementing a remote authentication - Major
* Use OAuth 2.0 authentication with 42.
* Integrate the authentication system, allowing users to securely sign in.
* Obtain the necessary credentials and permissions from the authority to enable a secure login.
* Implement user-friendly login and authorization flows that adhere to best practices and security standards.
* Ensure the secure exchange of authentication tokens and user information between the web application and the authentication provider. _** (auth with 42 only for one user, is that ok ?) **_

## Gameplay and user experience

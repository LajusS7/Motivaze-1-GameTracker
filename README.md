### Motivaze-1-GameTracker | Full-Stack Game Backlog & Game Review Application

We, Motivaze+1, developed GameTracker as a game tracking application that lets users browse game titles, manage and track personal game backlogs, view and share reviews on games, as well as keep track of game activity like the game platform and playtime.

## Main Pages

- **Home:** Main landing page that briefly introduces the application features and provides navigation to other sections.

- **Log In:** Prompts the user for their Username and Password to see the game catalog and manage their personal dashboard. Provides nagivation to the Register page if user does not have an account already.

- **Register:** Prompts the user to sign up by creating a Username and a Password, along with verifying their Password. Provides navigation to the Log In page if uesr has an account already.

- **Catalog:** Allows users to browse and search the game catalog, which includes games from RAWG Video Game Database and custom games added by users. Users can add games to their personal library, view game reviews and create, edit, or delete their own reviews. Users can add custom games to the catalog if they cannot find it in the database.

- **Dashboard:** Displays the user's personal game library and allows them to view their saved games, update each game's status, remove games from their library, and update each game's activity information.

- **About:** Provides information about the GameTracker project team.

## Application Structure Overview

- **Frontend:** React and Vite provide user interface, allowing user to browse games, manage their library, and write reviews. 
- **Backend:** Node.js and Express handle API requests, user authentication, and application functions.
- **Database:** MongoDB Atlas stores user accounts, games, library entries, and reviews.
- **External API:** RAWG Video Game Database provides game information for game catalog (limited catalog only shows first 20 games, plan to scale up to show more games in future).
- **Authentication:** JSON Web Tokens (JWT) are used to protect routes and user-specific information.

### Local Installation & Setup

## Prequesites
- Node.js
- MongoDB Atlas instance
- RAWG API Key

## Installation
1. Clone Repository:
    git clone https://github.com/LajusS7/Motivaze-1-GameTracker.git

2. Navigate to Project Folder:
    cd Motivaze-1-GameTracker

3. Install Dependencies:
    npm install

4. Create a '.env' file in the main project folder matching the template below:

    |    Environment Variable    |    Description    |    Example / Default Value    |

    - MONGODB_URI | MongoDB Atlas connection string | mongodb+srv://username:password@cluster-url/

    - JWT_SECRET | Secret used to sign authentication tokens | your_secret_key

    - RAWG_KEY | API key used to retrieve game information | your_rawg_api_key

## Backend Setup
1. Open a terminal in the project folder.

2. Install Dependencies (if not installed already):
    npm install

3. Start Express server:
    npm run server

4. Backend API runs at:
    http://localhost:3001

## Frontend Setup
1. Open a second terminal in the project folder.

2. Start React Development server:
    npm run dev

3. Open the local URL displayed in the terminal (typically):
    http://localhost:5173


### API Endpoint Specification Table

| Method | Endpoint | Auth Required | Description | Request Body Example | Expected Status |

|-----|-----|-----|-----|-----|-----|

| POST | `/api/auth/register` | No | Creates a new user account | `{ "username": "alex", "password": "SecurePass123!" }` | `201 Created` |

| POST | `/api/auth/login` | No | Authenticates an existing user and returns a JWT | `{ "username": "alex", "password": "SecurePass123!" }` | `200 OK` |

| GET | `/api/dashboard` | Yes | Retrieves dashboard welcome information | None | `200 OK` |

| GET | `/api/games` | No | Retrieves RAWG games and custom games | None | `200 OK` |

| POST | `/api/games` | Yes | Adds a custom game to the catalog | `{ "name": "Minecraft" }` | `201 Created` |

| GET | `/api/library` | Yes | Retrieves the user's game library | None | `200 OK` |

| POST | `/api/library` | Yes | Adds a game to the user's library | `{ "gameId": 3498, "gameName": "Grand Theft Auto V", "gameImage": "https://example.com/image.jpg", "status": "Want to Play" }` | `201 Created` |

| PUT | `/api/library/:id` | Yes (Owner) | Updates a game's library status | `{ "status": "Playing" }` | `200 OK` |

| DELETE | `/api/library/:id` | Yes (Owner) | Removes a game from the user's library | None | `200 OK` |

| POST | `/api/reviews` | Yes | Creates a review for a game | `{ "gameId": 3498, "gameName": "Grand Theft Auto V", "rating": 5, "reviewText": "Great game!" }` | `201 Created` |

| GET | `/api/reviews/game/:gameId` | Yes | Retrieves reviews for a specific game | None | `200 OK` |

| PUT | `/api/reviews/:id` | Yes (Owner) | Updates an existing review | `{ "rating": 4, "reviewText": "Updated review!" }` | `200 OK` |

| DELETE | `/api/reviews/:id` | Yes (Owner) | Deletes an existing review | None | `200 OK` |

### User Roles & Workflows
GaneTracker mainly supports registered users. Registered users can access their personalized library and features using their account information, meanwhile visitors have limited functionality while using the application and can only browse the games in the catalog.

The typical workflow for a user is:

1. **Register or Log in:** A new user will create an account username and verify their password, while existing users log in with their username and password.

2. **Browse the Catalog:** User visits the Catalog page to browse and search available games. They can also add custom games to the catalog if it is not already available.

3. **Add Games to Library:** User can select games they want to track and add them to their personal library.

4. **Write & Manage Reviews:** User can view reviews for games and submit their own reviews using a rating from 1-5, along with adding text to it. They can also edit or delete their own reviews.

5. **Manage Their Dashboard:** User can visit their Dashboard to view their personal game library. They can organize their tracked games by updating a game's status to one of the available options: 'Want to Play', 'Playing', 'Completed', or 'Dropped'. They can also remove games from their library.

6. **Account & Theme:** User can change the theme from Light or Dark, and can log out of their account when they are finished.

### AI Assistance Disclosure
Throughout this project, we used Claude to help assist with errors and debugging. It also helped guide us through the deployment process and explain so that we would understand and successfully deploy the app.

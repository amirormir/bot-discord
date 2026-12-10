# Modular Discord Bot

A Discord bot with a modular, well-structured architecture, using MongoDB for data persistence.

## Project Structure

```
ewa/
├── config/
│   └── config.js                    # Centralized configuration
├── handlers/
│   ├── messageHandler.js            # Main message handler
│   ├── imageModerationHandler.js    # Image moderation
│   ├── globalResponseHandler.js     # Global and ADC replies
│   ├── messageTemplateHandler.js    # Message template management
│   └── customGameHandler.js         # 5v5 queue management
├── models/
│   ├── WatchedUser.js               # Watched users model
│   ├── RandomResponseUser.js        # Random-reply target user model
│   ├── MessageTemplate.js           # Message templates model
│   ├── Player.js                    # 5v5 players model
│   ├── Queue.js                     # 5v5 queue model
│   └── PlayerStats.js               # Player statistics model
├── services/
│   └── discordBot.js                # Main bot service
├── utils/
│   ├── logger.js                    # Logging utility
│   ├── imageDetector.js             # Image detection
│   ├── teamBuilder.js               # 5v5 team-building algorithm
│   └── db.js                        # MongoDB connection
├── index.js                         # Main entry point
└── package.json
```

## Features

### 1. Image Moderation

- Watches a list of specific users (stored in MongoDB)
- Detects images and GIFs (attachments and links)
- Automatically deletes messages that contain images
- Replaces them with a substitute GIF captioned "crois le"
- Deletes the substitute message after 5 seconds

### 2. Random Replies

- Watches one specific user (configurable with a command)
- Replies with a random message every 2-3 messages
- Messages are configurable in `config/config.js`

### 3. Global Replies

- Replies every 5-6 messages with a random reply
- "Blessed" users are left out of the count (defined in the code)
- Replies (in French): "pas lu", "après qui ta demandé", "bodycount ?", etc.

### 4. ADC Replies

- Triggered when a specific user uses the words "adc", "ADC", "AD", etc.
- Automatic replies on the ADC/top lane theme

### 5. Message Templates

- Create and manage message templates
- Send them through a channel picker with `@everyone`
- Intuitive interface with drop-down menus

### 6. Custom 5v5 Queue

- Queue system to organize 5v5 games
- Role selection (Top, Jungle, Mid, ADC, Support, Fill)
- Skill levels (1-5) for balancing
- Backtracking algorithm for optimal team balance
- Player ranking and statistics
- Interactive interface with buttons and drop-down menus

## Commands

### Commands Available to All Members

#### Custom 5v5 Queue

- `!custom start`: Start a 5v5 queue
- `!custom stop`: Stop and clear the queue
- `!custom reset`: Clear the queue and start over
- `!custom reroll`: Rebuild the teams with the current players
- `!custom test`: Create 10 predefined test players
- `!custom random`: Create 10 players with random roles and levels

#### Stats and Ranking

- `!classement`: Show the player ranking
- `!stats <@user>`: Show a player's detailed stats

#### Other
- `!help`: Show the list of commands

### Admin Commands

#### Watched Users

- `!addwatch <userId>`: Add a watched user
- `!removewatch <userId>`: Remove a watched user

#### Random Replies

- `!setrandomuser <userId>`: Set the target user for random replies
- `!removerandomuser`: Turn random replies off

#### Templates

- `!createtemplate <name> <content>`: Create a message template
- `!listtemplates`: List all templates
- `!deletetemplate <name>`: Delete a template
- `!sendmessage`: Send a message through the picker

#### Administration

- `!resetclassement`: Reset the ranking (admins only)

## Configuration

### Environment Variables

Create a `.env` file at the project root:

```
DISCORD_TOKEN=your_discord_token
MONGO_URL=your_mongodb_url
# TCGarden (tcgarden/README.md): same secret as BOT_API_SECRET on the website
TCGARDEN_BOT_SECRET=
```

### TCGarden

The `!vitrine`, `!best`, `!profil`, `!booster`, `!carte` and `!tcg` commands post animated GIFs from the TCGarden card game: see [tcgarden/README.md](tcgarden/README.md).

### MongoDB

- All data is stored in MongoDB
- Automatic connection at startup
- Mongoose models for persistence

## Installation

```bash
npm install
```

## Running

```bash
npm start
```

## Architecture

### Modular Pattern

- **Separation of concerns**: each class has a single responsibility
- **Dependency injection**: dependencies are passed in through the constructor
- **Centralized configuration**: all constants live in a single file
- **Unified logging**: one logging system with specialized methods
- **MongoDB persistence**: data is stored in the database with Mongoose

### Handlers

- `MessageHandler`: coordinates the other handlers and processes commands
- `ImageModerationHandler`: handles image moderation
- `GlobalResponseHandler`: handles global and ADC replies
- `MessageTemplateHandler`: handles message templates
- `CustomGameHandler`: handles the 5v5 queue and the ranking system

### Models

- `WatchedUser`: users watched for moderation
- `RandomResponseUser`: target user for random replies
- `MessageTemplate`: message templates
- `Player`: players in the 5v5 queue
- `Queue`: state of the 5v5 queue
- `PlayerStats`: player statistics

### Utils

- `Logger`: logging system with specialized methods
- `ImageDetector`: detects images in messages
- `TeamBuilder`: backtracking algorithm that balances 5v5 teams
- `db.js`: MongoDB connection and configuration

### Services

- `DiscordBot`: main service that handles the Discord connection and interactions

## Error Handling

- Handling of uncaught errors
- Graceful shutdown on `SIGINT` and `SIGTERM`
- Detailed error logging
- Try-catch in every handler
- MongoDB error handling

## Security

- Sensitive commands are restricted to administrators
- Custom queue and ranking commands are open to all members
- User input validation
- Secure handling of tokens and URLs

## Extensibility

The modular structure makes it easy to add new features:

1. Create a new handler in `handlers/`
2. Create the Mongoose models it needs in `models/`
3. Register it in `MessageHandler` or `DiscordBot`
4. Configure its settings in `config/config.js` or in the database

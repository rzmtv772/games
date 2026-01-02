# Funny Times - Production Gaming Platform

A comprehensive browser-based gaming platform inspired by Yandex Games, featuring 300+ games, user profiles, economy system, and analytics.

## Features

- **300+ Games**: Diverse collection across multiple categories
- **User Profiles**: Avatars, levels, XP, achievements
- **Economy System**: Coins and gems, shop with items
- **Analytics**: Leaderboards, statistics, trending games
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Dark Mode**: Modern UI with glassmorphism effects

## Project Structure

```
funny times/
├── index.html          # Main homepage
├── game.html           # Individual game page
├── profile.html        # User profile page
├── shop.html           # Shop page
├── leaderboard.html    # Leaderboard page
├── styles.css          # Global styles
├── games.json          # Game database
├── shop.json           # Shop items
├── achievements.json   # Achievement definitions
└── js/
    ├── auth.js         # User authentication & data
    ├── games.js        # Game management
    ├── profile.js      # Profile functionality
    ├── economy.js      # Shop & economy
    ├── analytics.js    # Leaderboards & analytics
    └── ui.js           # UI interactions
```

## How to Run Locally

1. Ensure you have Python installed
2. Navigate to the project directory
3. Run the following command:

```bash
python3 -m http.server 8000
```

4. Open your browser and go to `http://localhost:8000`

## Technical Details

- **Frontend**: Vanilla HTML, CSS, JavaScript (ES6 Modules)
- **Data Storage**: localStorage (simulates backend)
- **Styling**: Modern CSS with glassmorphism, responsive design
- **Architecture**: Modular JavaScript with separation of concerns

## Game Categories

- Action
- Puzzle
- Arcade
- Strategy
- Idle
- Racing
- Simulation

## Economy System

- **Coins**: Earned through gameplay
- **Gems**: Premium currency for special items
- **Shop Items**: Avatars, frames, themes, boosters

## Analytics & Metrics

- Game play counts
- User engagement tracking
- Leaderboards by level, playtime, games played
- Trending algorithms based on popularity scores

## Future Enhancements

- Backend API integration
- Multiplayer features
- Social sharing
- Advanced achievements
- Tournament system

## License

This project is for educational and demonstration purposes.
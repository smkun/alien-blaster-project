# Alien Blaster

Alien Blaster is an interactive web-based game where players must defend against waves of aliens. Using keyboard controls, players can shoot lasers and rockets to destroy incoming alien forces while collecting health and ammo power-ups to sustain their defense.

## Play it here
[Play Alien Blaster!](https://smkun.github.io/alien-blaster-project/)

![Gameplay GIF](/images/gamePlay.gif)

## Features

-   Start and navigate through increasing waves of aliens.
-   Use keyboard controls to move the soldier and fire weapons.
-   Dynamic game elements like health and ammo power-ups.
-   Global high score leaderboard powered by Firebase.

## Game Controls

-   **Arrow Up/Down:** Move the soldier up and down.
-   **Space Bar:** Shoot a laser.
-   **R:** Fire a rocket.

## Prerequisites

Before running this project, you will need the following:

-   A modern web browser that supports HTML5, CSS3, and JavaScript ES6.

## Setup

To run Alien Blaster locally, follow these steps:

1. Clone the repository to your local machine:
    ```bash
    git clone https://github.com/your-username/alien-blaster.git
    ```
2. Open the `index.html` file in your web browser to start the game.

### Firebase Setup for High Scores
This project uses Firebase Realtime Database for a global high score leaderboard. To run the game with this feature, you will need to set up your own Firebase project.

1.  **Create a Firebase Project:** Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2.  **Set up a Realtime Database:** In your new project, create a Realtime Database. For initial setup, you can start in "test mode".
3.  **Get Your Firebase Config:** In your project settings, create a new web app to get your `firebaseConfig` object.
4.  **Update `game.js`:** Open the `game.js` file and replace the placeholder `firebaseConfig` object at the top of the file with your own configuration.

## File Structure

-   `index.html` - The main HTML document.
-   `styles.css` - Contains all the styles related to the game.
-   `game.js` - The JavaScript file that contains the game's logic.
-   `images/` - This folder contains all the images used in the game.
-   `fonts/` - Contains custom fonts used in the game.

## Credits

Music by Luis Humanoide from Pixabay - Space Adventues Orchestral Music - Star Wars Style
Rocket Sound Effect from Pixabay - Bad Explosion
Laser Sound Effect from Pixabay - Blaster 2
Vitals - Hearbeat MEdical Cardiogram Animation - Videezy by adyligou


## Contributing

Interested in contributing to Alien Blaster? Go for it !!

Enjoy playing and enhancing Alien Blaster!

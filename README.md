# badminton_doubles_matchmaker
A smart, client-side web application designed to automatically generate balanced doubles matches for badminton group play.

#### How it Works

This app uses a mathematical Hill-Climbing Optimization Algorithm to ensure players are matched fairly based on their session performance.

- Winners receive +1, losers receive -1.
- The algorithm evaluates thousands of combinations per round to pair high-scoring players with low-scoring players, targeting a combined team score of 0.
- Enforces strict rules like "no repeat partners" and ensures 0-game newcomers are paired with average-scoring players.
- Built-in queue management ensures fair rotations if there are more players than available courts.

#### Features

- Zero Backend: Runs entirely in the browser (React + Tailwind) as a single HTML file.
- Match Timer: Built-in 15-minute countdown for easy round management.
- Dynamic Roster: Easily add players, or toggle them active/inactive if they arrive late or leave early.
- Export Data: Download the final leaderboard and complete match history to a .csv file at the end of the night.

#### Usage

You can use this app instantly by visiting the live GitHub Pages link: https://towbsss.github.io/badminton_doubles_matchmaker/

Alternatively, download the index.html file and double-click it to run it locally in any web browser without an internet connection.

<i>Made with assistance from Google Gemini Canvas.</i>

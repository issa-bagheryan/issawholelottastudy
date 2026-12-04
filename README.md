
# Issa Whole Lotta Study
<img width="1279" height="983" alt="image" src="https://github.com/user-attachments/assets/442c30b3-10bb-421b-b30c-18ce211eea05" />

A personal study tracker built to manage daily tasks, track study time, and keep an overview of study habits and progress.

Designed as a personal productivity tool, with a minimal interface and a focus on keeping everything in one place.

## Features

- **Daily Task Management** – Add, edit, complete, and remove tasks. Set estimated study times and add notes.
- **Focus Timer** – Track time spent on individual tasks with a built-in timer.
- **Study Statistics** – Monitor daily study time, completed tasks, and progress toward a daily study goal.
- **Progress Visualisation** – View weekly study activity and an 18-week activity heatmap.
- **Study Streaks** – Keep track of consecutive days with recorded study activity.
- **Data Export** – Export study history as CSV.
- **Backup & Restore** – Back up and restore your study data using JSON files.
- **Cross-device Sync** – Sync data between devices through a private GitHub repository.
- **Dark & Light Themes** – Switch between themes with persistent preferences.
- **Responsive Interface** – Designed to work on desktop and mobile devices.

## Data & Privacy

- Study data is stored locally in the browser using `localStorage`.
- No external database is required.
- Optional cross-device synchronisation uses the GitHub Contents API and a private repository.
- GitHub authentication credentials are stored locally on each device.
- Manual JSON backups are available at any time.

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript
- Browser Local Storage
- GitHub REST API

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/issa-bagheryan/study-ledger.git
   ```

2. Open `index.html` in your browser.

3. Start adding tasks and tracking your study sessions.

No installation, build process, or additional dependencies required.

## GitHub Sync

Cross-device synchronisation is optional.

To enable it:

1. Create a private GitHub repository for your study data.
2. Generate a fine-grained personal access token with access to that repository.
3. Grant the token repository contents read and write permissions.
4. Open the app's sync settings and enter your GitHub username, repository name, and token.

The app will handle synchronisation and keep the study data consistent across connected devices.

**Note:** The GitHub token is stored in browser local storage. Use a dedicated token with access limited to the data repository.

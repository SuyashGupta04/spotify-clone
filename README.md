🎵 Spotify Clone

A Spotify-inspired music streaming web app built using React.js.
This project replicates the core UI and player functionality of Spotify, including navigation, playlists, and an audio player.

🚀 Features

🎧 Music Player – Play, pause, skip, and control songs.

🖼️ Spotify-like UI – Sidebar navigation, display area, and bottom player bar.

🌐 Routing – Seamless page navigation using React Router.

📦 Context API – Global state management for audio player (track info, playback state).

🎨 Responsive Design – Styled with Tailwind CSS for a modern dark theme.

🛠️ Tech Stack

React.js – Frontend framework

React Router DOM – Page routing

Context API – Global state management

Tailwind CSS – Styling

HTML5 <audio> API – Music playback

📂 Project Structure

spotify-clone/
│── public/               # Static files
│── src/
│   ├── components/       # Reusable UI components (Sidebar, Player, Display)
│   ├── context/          # PlayerContext (global state for audio)
│   ├── assets/           # Images, logos, icons
│   ├── App.jsx           # Main layout
│   ├── main.jsx          # React entry point
│   ├── index.css         # Global styles
│── index.html            # Entry HTML file
│── package.json          # Dependencies & scripts
│── README.md             # Project documentation

⚙️ Installation & Setup

Clone the repository

git clone https://github.com/yourusername/spotify-clone.git
cd spotify-clone


Install dependencies

npm install


Run the project

npm run dev


Open in browser

http://localhost:5173/

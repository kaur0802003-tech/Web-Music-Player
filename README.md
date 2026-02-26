# Web-Music-Player

🎵 Music Player Web App

A modern, responsive Web Music Player built using HTML, CSS, and JavaScript.
This project provides a smooth audio playback experience with playlist management, shuffle, repeat, volume control, and an elegant UI.

📌 Project Overview

The Music Player is a fully functional front-end audio player that allows users to:

Play / Pause songs

Skip to Next / Previous tracks

Shuffle playlist

Repeat tracks

Control volume

Seek through audio duration

Open / Close playlist sidebar

It features a clean UI design with smooth transitions and responsive layout for different screen sizes.

🚀 Features
🎶 Audio Controls

▶ Play / ⏸ Pause

⏭ Next Song

⏮ Previous Song

🔁 Repeat Mode

🔀 Shuffle Mode

🔊 Volume Control

🎚 Seek Bar with Live Time Update

📂 Playlist

Dynamic playlist generation using JavaScript

Highlight currently playing track

Sidebar toggle for playlist visibility

Overlay effect on mobile screens

🎨 UI & Design

Modern dark theme

Glassmorphism effects

Responsive layout (Mobile + Desktop)

Smooth animations & transitions

Custom range sliders

🛠️ Technologies Used

HTML5 – Structure

CSS3 – Styling & Responsive Design

JavaScript (ES6) – Functionality & Audio Control

Google Fonts (Inter)

Material Symbols (Icons)

📁 Project Structure
Music-Player/
│
├── index.html        # Main HTML file
├── style.css         # Styling file
├── script.js         # JavaScript functionality
│
├── image/            # Album posters & background images
├── music/            # MP3 audio files
└── favicon.svg
⚙️ How It Works
1️⃣ Music Data Array

All songs are stored inside a musicData array in script.js.

const musicData = [
  {
    title: "California Love",
    album: "Cheema Y",
    year: 2025,
    artist: "Cheema Y x Anyway",
    musicPath: "music/song1.mp3"
  }
];
2️⃣ Dynamic Playlist Creation

Playlist items are generated automatically using JavaScript loop.

3️⃣ Audio Control

The app uses the built-in JavaScript Audio() object:

const audioSource = new Audio(musicData[currentMusic].musicPath);
4️⃣ Interactive Controls

Event listeners handle:

Play button

Seek bar input

Volume adjustment

Shuffle & Repeat toggle

📱 Responsive Design
Screen Size	Layout Behavior
Mobile	Playlist opens as side modal
Tablet	Centered player layout
Desktop	Playlist permanently visible
▶️ How to Run the Project

Download or clone the repository:

git clone https://github.com/kaur0802003-tech/Web-Music-Player.git

Open the folder.

Double-click index.html
OR

Use Live Server (VS Code recommended).

No backend or installation required.

🔧 Customization
➕ Add New Songs

Add a new object inside the musicData array:

{
  backgroundImage: "image/new.jpg",
  posterUrl: "image/new.jpg",
  title: "New Song",
  album: "Album Name",
  year: 2026,
  artist: "Artist Name",
  musicPath: "music/newsong.mp3"
}
🎨 Change Theme Colors

Modify CSS variables inside :root in style.css.

💡 Future Improvements

Add search feature in playlist

Add drag & drop song upload

Add progress animation effects

Add light/dark theme toggle

Add local storage for last played song

Add equalizer animation

📸 Preview

Modern dark music player with animated controls and dynamic playlist.

👨‍💻 Author

Preet Chaudhary

Web Developer

📜 License

This project is open-source and free to use for learning purposes.


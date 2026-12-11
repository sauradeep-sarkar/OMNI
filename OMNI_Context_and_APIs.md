# OMNI Project Context & API Collection

## Project Context
OMNI is a feature-rich, high-performance Discord music bot written in Python. It is designed to provide seamless audio playback with an intuitive and dynamic user interface. 

**Key Features:**
- **Playback Support:** Plays audio from YouTube, Spotify, Apple Music, and direct URLs, automatically resolving playable media sources.
- **Queue Management:** Features comprehensive queue controls including add, remove, clear, reorder, shuffle, skip, stop, and pause.
- **Playback Modes:** Supports track looping, queue looping, and an "Autoplay" feature (Infinite Radio) based on similar songs.
- **Interactive UI:** Utilizes an embedded player in Discord with dynamic buttons, a progress bar, and a dropdown for similar song recommendations. Image generation (via Pillow) is used to draw custom player cards.
- **User Playlists:** Allows users to save favorite songs into a personal, server-specific database using SQLite.
- **Server Isolation:** Ensures that each Discord server has its own independent queue and player state.
- **Cross-Platform:** Includes setup support for standard PC/Server environments (Windows/Linux) as well as mobile environments (Android via Termux).

## List of APIs, Libraries, and Dependencies Used

### External Engines / System Dependencies
- **FFmpeg:** The core external binary required to encode and stream live audio chunks over Discord's voice protocol.
- **SQLite:** A lightweight, native Python database engine used to store user playlists.

### Python APIs and Packages
- **Discord API (`discord.py`):** The core framework used to interact with the Discord API. It handles bot connections, Slash Commands, voice channel connections, and interactive UI components (buttons, dropdowns).
- **`yt-dlp`:** A media extraction library used to bypass restrictions, scrape metadata, and resolve the actual direct media streams (`.m3u8` or `.webm`) from platforms like YouTube, Spotify, and Apple Music.
- **YouTube Music API (`ytmusicapi`):** An unofficial API client for YouTube Music. It is extensively used for rapid text-based searches, autocomplete suggestions, and powering the recommendation engine for the "Autoplay / Similar Songs" feature.
- **Pillow (PIL):** The Python Imaging Library used behind the scenes to dynamically generate and draw customized graphical music player cards.
- **PyNaCl:** A networking and encryption library specifically required by `discord.py` to support securely transmitting audio data to Discord voice channels.
- **`python-dotenv`:** A utility for securely loading environment variables (like `DISCORD_TOKEN`) from a local `.env` file.
- **`davey`:** An additional package listed in the project dependencies (specifically handled for Termux installations alongside `maturin`).

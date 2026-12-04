# SplitScreen PC Hub

A static guide for finding and setting up local multiplayer on a Windows PC. SplitScreen PC Hub brings together PC games with native shared-screen or split-screen play, tools that can help run multiple game instances, and practical couch co-op setup advice.

## What’s inside

- **Game discovery:** featured native local multiplayer games, more titles, and recommendations grouped by genre.
- **Tools and mods:** an overview of Nucleus Co-op, SplitScreen.Me, and Universal Split Screen, plus examples of games supported by community tools.
- **Setup help:** hardware and controller suggestions and a short troubleshooting checklist.
- **Further reading:** links to co-op databases, Steam lists, community resources, and player statistics.

The page is an informational directory. It does not launch games, install tools, verify current game compatibility, or provide its own multiplayer functionality. Support can vary by game version, platform, and community handler, so check the linked resources before setting up a game.

## Usage and installation

There is nothing to install and no build step. The project is a single HTML page with CSS embedded in the file.

### Open it locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Use the page navigation to browse native games, tools, genre recommendations, setup tips, and resources.

```powershell
git clone https://github.com/Otterdays/Friend-Split-Screen.git
cd Friend-Split-Screen
Start-Process .\index.html
```

The hero background image is loaded from the internet, and external resource links require an internet connection. The rest of the page can be opened directly from disk.

### Serve it locally (optional)

If you prefer a local web server, run Python from the repository folder and visit the address shown in the terminal:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## Technical details

- **Type:** static, single-page website.
- **Entry point:** `index.html`.
- **Technologies:** HTML and embedded CSS; no JavaScript, package manager, backend, or build tooling is required.
- **External content:** a remote Picsum hero image and links to third-party game and community resources.
- **Layout:** responsive CSS grid and navigation; no local image or font assets are included.

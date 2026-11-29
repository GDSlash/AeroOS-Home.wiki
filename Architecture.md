# Architecture

This page explains how aeroOS is structured and how its different components work together.

aeroOS is a browser-based desktop environment built with standard web technologies. Rather than running as a traditional operating system, it runs inside a web browser and recreates the experience of a desktop environment through HTML, CSS, and JavaScript.

## Core Structure

The project is organized into several main areas:

| Component | Purpose |
|---|---|
| `desktop.html` | Main desktop environment and entry point. |
| `applications/` | Individual applications opened inside desktop windows. |
| `assets/` | Images, icons, interface graphics, and other resources. |
| `core/` | Shared desktop functionality and system logic. |
| `ui/` | Reusable interface components and styling. |

## How It Works

### Desktop Environment
The desktop acts as the central interface. It manages the menu bar, desktop shortcuts, windows, Dock, Launchpad, Spotlight, and Notification Center.

### Window Manager
Applications open in movable, resizable windows. The window manager handles window controls, focus, stacking order, minimizing, maximizing, and closing.

### Applications
Each application lives in its own HTML page and is displayed inside an iframe within an aeroOS window. This keeps application interfaces separated from the main desktop.

### File System
aeroOS uses browser-based storage through IndexedDB to maintain files and folders. This allows Finder, the desktop, and other system features to access shared user data.

### Persistent Settings
Browser storage is used to retain supported preferences and data between sessions. Since aeroOS runs in a browser, its storage is tied to that browser's site data.

## Technology Stack

- **HTML** — desktop structure and application interfaces.
- **CSS** — Aqua-inspired styling, animations, and window layouts.
- **JavaScript** — desktop behavior, application management, and system interactions.
- **IndexedDB** — persistent file and folder storage.
- **Local Storage** — supported preferences and lightweight settings.
- **GitHub Pages** — static website hosting.

## Important Notes

- aeroOS is a web-based desktop simulation, not a bootable operating system.
- Applications run within the browser and are subject to browser security restrictions.
- External applications embedded through iframes may not work if their websites block embedding.
- Clearing browser site data may remove locally stored files and settings.

[Back to Home](Home)
# Applications & Windows

aeroOS includes a collection of built-in applications that recreate the experience of using a traditional desktop environment.

Applications open inside individual desktop windows, allowing you to work with multiple applications at the same time.

## Applications

Each application has its own HTML page located in the `applications/` directory. The desktop loads these pages inside windows using iframes.

Some applications provide external web experiences, while others use interfaces built directly into aeroOS.

### Built-in Applications

| Application | Description |
|---|---|
| Finder | Browse and manage files and folders. |
| Music | Access a web-based music experience. |
| Minecraft | Play Minecraft through an embedded web experience. |
| Web Browser | Open the Klar browser web application. |
| Chess | Play chess through an embedded web experience. |
| QuickTime | A QuickTime 7-inspired media player for local audio and video. |
| App Store | Browse the application's store interface. |
| System Preferences | Access desktop settings and preferences. |

Other applications are included as part of the Launchpad collection, with functionality varying by application.

## Application Windows

When an application is opened, aeroOS creates a desktop window containing its interface.

Windows can be moved, resized, minimized, maximized, and closed.

### Window Controls

Each window has three controls in its title bar:

| Control | Function |
|---|---|
| Close | Closes the application window. |
| Minimize | Hides the window while keeping it available to reopen. |
| Maximize | Expands the window. |

The three controls share a synchronized hover effect, so hovering over one highlights all three.

## Window Management

aeroOS supports multiple application windows at once.

The desktop manages:
- Window positioning and resizing.
- Active-window focus.
- Window stacking and layering.
- Minimized windows.
- Maximized windows.
- Application launching and closing.

Clicking a window brings it to the foreground.

## Launching Applications

Applications can be opened through several parts of aeroOS:

- **Launchpad** — Browse the available applications.
- **Dock** — Quickly access frequently used applications.
- **Spotlight** — Search for applications by name.
- **Desktop Shortcuts** — Open applications directly from desktop icons.

## External Applications

Some applications load external websites inside iframes.

For example:
- Music uses `gdsmusic.vercel.app`.
- Minecraft uses `eaglercraft-1-8-wasm.vercel.app`.
- Web Browser uses the Klar web application.
- Chess uses `chess.vercel.app`.

External websites may prevent themselves from being embedded. If this happens, the application may display an error or remain blank.

## QuickTime

QuickTime is a locally implemented media player inspired by QuickTime 7.

It supports:
- Opening local audio and video files.
- Dragging and dropping media into the player.
- Playback and pause controls.
- Seeking through media.
- Volume adjustment.
- Fullscreen playback.
- Picture-in-Picture where supported by the browser.

[Back to Home](Home)
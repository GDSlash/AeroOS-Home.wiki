# Finder & File Storage

Finder is aeroOS's built-in file manager. It provides a familiar desktop-style interface for browsing, organizing, and managing files and folders.

Files are stored locally in the browser using IndexedDB, allowing your data to persist between sessions without requiring a backend server.

## Finder Overview

Finder provides several tools for managing your files:

- **Icon View** — Browse files and folders using icons.
- **List View** — View items in a detailed list.
- **Navigation** — Move between folders using back and forward controls.
- **Search** — Find files and folders by name.
- **Quick Look** — Preview supported files without opening another application.
- **Context Menus** — Access actions for individual files and folders.

## File Management

Finder supports several common file operations:

| Feature | Description |
|---|---|
| Create folders | Create new folders to organize your files. |
| Create text files | Make new text documents directly in Finder. |
| Upload files | Import files from your device. |
| Rename | Change the names of files and folders. |
| Move | Organize items by moving them between folders. |
| Drag and drop | Move items using Finder's drag-and-drop interface. |
| Download | Save stored files back to your device. |
| Trash | Delete items by moving them to the Trash. |
| Restore | Recover items from the Trash. |
| Empty Trash | Permanently remove trashed items. |

## Finder Locations

aeroOS includes several built-in locations:

- **Macintosh HD** — The main disk-style entry point.
- **Desktop** — Contains desktop shortcuts and files.
- **Downloads** — Stores files downloaded or added to the aeroOS file system.
- **Trash** — Holds deleted items until the Trash is emptied.

## Desktop Integration

The Desktop folder in Finder is directly connected to the aeroOS desktop.

This means that files and folders placed in the Desktop directory can appear on the desktop itself. Built-in shortcuts, such as Macintosh HD, OS Original, Music, and Minecraft, are also represented as entries in Finder.

Changes made to the Desktop folder are reflected in the desktop interface.

## Storage System

aeroOS uses **IndexedDB** for browser-based file storage.

- Database: `aeroOS-files`
- Object store: `entries`

Files and folders are stored as entries in this database. Finder and the desktop use the same storage system, allowing them to share data.

### Storage Limitations

Because storage is browser-based:

- Files are stored within the browser's site data.
- Storage availability depends on the browser and device.
- Clearing site data may permanently remove stored files.
- Files are not automatically synchronized across different browsers or devices.

## Tips

- Use folders to keep your files organized.
- Use Quick Look to preview supported files.
- Remember to download important files as backups.
- Avoid clearing aeroOS site data if you want to preserve your stored files.

[Back to Home](Home)
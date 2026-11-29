# Development & Troubleshooting

This page provides an overview of the aeroOS development environment, project structure, and common troubleshooting steps.

## Development Overview

aeroOS is an open-source, browser-based desktop environment built primarily with HTML, CSS, and JavaScript.

It is designed to run as a static website without requiring a backend server.

### Technology

| Technology | Purpose |
|---|---|
| HTML | Desktop and application structure. |
| CSS | Aqua-inspired interface styling and animations. |
| JavaScript | Window management, application behavior, and system functionality. |
| IndexedDB | Persistent file and folder storage. |
| Local Storage | Lightweight browser-side preferences and settings. |
| GitHub Pages | Hosting the desktop environment. |

## Repository Structure

The main project files are organized into the following directories:

| Path | Purpose |
|---|---|
| `desktop.html` | Main desktop environment. |
| `applications/` | Individual application pages. |
| `assets/` | Images, icons, graphics, and other resources. |
| `assets/img/` | Interface images and application artwork. |
| `assets/misc/` | Window controls and miscellaneous interface assets. |

## Running aeroOS Locally

You can run aeroOS through a local development server or by hosting it on a static website platform.

### Using GitHub Pages

The hosted version is available at:

[Open aeroOS](https://gdslash.github.io/AeroOS-Home/)

Changes pushed to the configured publishing branch become available after GitHub Pages finishes deploying the updated site.

### Local Development

1. Clone or download the repository.
2. Open the project directory.
3. Start a local static web server.
4. Open the local server address in your browser.

A local server is recommended because browser storage, iframe behavior, and certain web APIs may behave differently when opening files directly.

## Troubleshooting

### Desktop Does Not Load Correctly

Try the following:

- Reload the page.
- Check your internet connection.
- Make sure all project assets are present.
- Check the browser developer console for JavaScript errors.

### Finder Files Are Missing

Finder stores files and folders in browser-based IndexedDB storage.

If files are missing:

- Make sure you are using the same browser and website address.
- Check whether browser site data was cleared.
- Avoid private browsing sessions for important stored files.
- Check whether the browser is blocking site storage.

Clearing browser site data can permanently delete locally stored aeroOS files.

### Applications Display a Blank Screen

Some applications load external websites through iframes.

If an application does not load:

- Check your internet connection.
- Reload the application.
- Check whether the external website is available.
- Consider whether the external website blocks iframe embedding.

Not every external website permits being displayed inside another website.

### Dock or Desktop Icons Are Missing

- Reload aeroOS.
- Check that the relevant files exist in the `assets/` directory.
- Verify that asset paths and filename capitalization are correct.

### GitHub Pages Is Not Updating

If recent changes do not appear:

1. Check that your changes were committed to the publishing branch.
2. Open the repository's **Actions** tab.
3. Check whether the latest Pages deployment completed successfully.
4. Wait for deployment to finish.
5. Reload the website, preferably with a hard refresh.

## Contributing

Contributions can help improve aeroOS, fix bugs, and add new functionality.

When making changes:

- Keep the interface consistent with the existing Aqua-inspired design.
- Test changes in a browser before committing.
- Avoid breaking existing desktop and Finder functionality.
- Keep application pages and shared assets organized.
- Document significant changes when appropriate.

## Reporting Issues

When reporting a problem, include:

- A description of what happened.
- Steps to reproduce the issue.
- Your browser and operating system.
- Any relevant console errors.
- Screenshots when they help explain the problem.

You can report issues through the repository:

[GitHub Issues](https://github.com/GDSlash/AeroOS-Home/issues)

[Back to Home](Home)
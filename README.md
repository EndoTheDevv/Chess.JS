# Chess.JS

This repository provides two ways to open the Chess web app. Both load the game from the same hosted game script; the game itself is not copied into this repository.

## Chromebook and school laptop: download and run the HTML file

You do **not** need GitHub Pages or a website deployment.

1. Open the repository's **Code** tab.
2. Open `index.html`.
3. Press **Raw** (or open the raw file view).
4. Download/save the page as `index.html`. Make sure it keeps the `.html` extension, not `.txt`.
5. Open the Chromebook **Files** app and find the downloaded `index.html`.
6. Double-click it, or right-click and choose **Open with Chrome**.
7. The Chess page should load. You can bookmark the local file in Chrome for easier access.

If Chrome refuses to open the file, try opening Chrome and pressing **Ctrl+O**, then selecting the downloaded `index.html`.

The HTML file is only a small launcher. It loads the actual game from the Supabase script URL inside the file, so the device still needs an internet connection and access to that service. Some school devices may block local HTML files or the game host.

## School iPad: install the bookmarklet

The bookmarklet opens Chess in a new browser tab. It does not install an APK or require an app store.

1. Open this repository's `bookmarklet.txt` file on the iPad.
2. Copy the entire line beginning with `javascript:`.
3. In Safari, open any ordinary webpage.
4. Add that page to Bookmarks.
5. Open the Bookmarks list, find the bookmark you just made, and choose **Edit**.
6. Rename it **Chess.JS**.
7. Replace the bookmark's web address/URL with the copied line beginning with `javascript:`.
8. Save the bookmark.
9. Visit a normal webpage and tap the **Chess.JS** bookmark to launch the game.

If Safari blocks the new tab, allow pop-ups if that setting is available, then try again. School-managed iPads may block bookmarklets, pop-ups, or the hosted game script through device restrictions. Those restrictions can only be changed by the school's administrator.

## Files

- `index.html` — launcher page to download and open on Chromebooks and laptops.
- `manifest.json` — basic web app manifest (not required to run the local HTML file).
- `bookmarklet.txt` — copyable iPad bookmarklet.

## Hosting note

No website hosting is required for the Chromebook/laptop method. The page loads the game script from the Supabase endpoint configured in `index.html`; the HTML file does not contain the full game or work offline.

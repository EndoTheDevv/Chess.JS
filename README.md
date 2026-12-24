# Chess

This repository provides two ways to open the Chess web app. Both load the game from the same hosted game script, so the game itself is not copied into this repository.

## Chromebook and school laptop

1. Open the repository's **Settings** tab on GitHub.
2. Open **Pages** in the left sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish the site.
6. Open:

   https://endothedevv.github.io/Chess.JS/

Bookmark that page for quicker access. If your school network blocks GitHub Pages or the game host, the page may not load.

## School iPad: install the bookmarklet

The bookmarklet opens Chess in a new browser tab. It does not install an APK or require an app store.

1. Open this repository's `bookmarklet.txt` file on the iPad.
2. Copy the entire line beginning with `javascript:`.
3. In Safari, open any ordinary webpage.
4. Add that page to Bookmarks.
5. Open the Bookmarks list, find the bookmark you just made, and choose **Edit**.
6. Rename it **Chess**.
7. Replace the bookmark's web address/URL with the copied line beginning with `javascript:`.
8. Save the bookmark.
9. Visit a normal webpage and tap the **Chess** bookmark to launch the game.

If Safari blocks the new tab, allow pop-ups if that setting is available, then try again. School-managed iPads may block bookmarklets, pop-ups, or the hosted game script through device restrictions. Those restrictions can only be changed by the school's administrator.

## Files

- `index.html` — browser entry page for Chromebooks and laptops.
- `manifest.json` — basic web app manifest.
- `bookmarklet.txt` — copyable iPad bookmarklet.

## Hosting note

The page loads the game script from the Supabase endpoint configured in `index.html`. GitHub Pages hosts the wrapper page; it does not host or replace the game backend.

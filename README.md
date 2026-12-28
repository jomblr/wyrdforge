# wyrdforge
wyrdcry list building


## Using it

The app has two modes, picked by the web address:

- **Public** (the hosted site): shows the game data in `data/`. Visitors can add their own entries, which are saved in their browser, but can't change the shared data. Add `?mode=public` to preview this locally.
- **Local** (`localhost`, or `index.html` opened as a file): full editing, import and export. To start with the data in `data/`, run a local server such as `npx serve .`; opened as a file, the app can't read `data/` and starts empty.

To update the public site's data, use **Export all** locally, replace the files in `data/` with the ones in the zip, and push to `main`.

# YouTube-style video browser

An unofficial student project for browsing a curated video collection. [index.html](index.html) contains the HTML, CSS, JavaScript, and video list. You can browse without signing in.

## Run locally

From the folder containing `index.html`, start a local server with Python 3:

```sh
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/) in your browser. Video thumbnails and playback require an internet connection.

## Try it

- Choose **Coding** and type `Python` in the search box to find *Learn Python - Full Course*. Search matches the title, channel, or category within the selected view. **All** and **Trending** both show the full collection when the search box is empty.
- Select a video to open the embedded player. Use **Watch on YouTube** to open it in a new tab. Opening a video adds it to **History**.
- Click **+ Watch Later** on a video card to save it. Clear the search box and open **Watch Later** in the sidebar to see your selection. Click **✓ Saved** to remove it.

History and Watch Later use the browser’s local storage. Reopen the same local address in the same browser profile to see them again.

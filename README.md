# Pocket Arcade

## Run the application

From the project root, start a local static web server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## Smart TV browsers

The app automatically enables its TV layout and remote navigation in common LG webOS and Samsung Tizen browsers. If detection does not work, add `?tv=1` to the page URL. Use the remote's arrow keys to move focus and OK/Enter to open an item.

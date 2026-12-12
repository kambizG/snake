# Cinema and Pocket Arcade Mobile

## Run the application

From the project root, start a local static web server:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000> for the movie library, or <http://localhost:8000/index_mobile.html> for the original arcade.

The movie library reads movies from a same-origin `/movies/` endpoint that returns Nginx's JSON directory listing. The included [nginx-movies.conf.example](./nginx-movies.conf.example) shows the required Nginx configuration. Python's static server is useful for previewing the page, but it does not provide that movie endpoint.

The movie page supports remote navigation in common LG webOS and Samsung Tizen browsers. Use the remote's arrow keys to move focus and OK/Enter to open a movie. Add `?tv=1` to force TV remote navigation in a desktop browser.

TV browser codec support varies by model. MKV containers are commonly unsupported in browser playback; MP4 with H.264 video and AAC audio is a more compatible option. When an MKV fails, iOS offers a VLC handoff; other browsers offer a copyable stream link for VLC's Open Network Stream.

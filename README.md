# Where do my photos show up?

A self-audit page: search with your own photo and see what is public.

## Quick start

1. Install Hugo (extended not required).
2. Set `faceseekRef` in `hugo.toml`.
3. `hugo server`

```bash
hugo server
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.

## The embed

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Elsewhere

A hosted face-search site, if you want one: https://faceecho.com

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## License

MIT

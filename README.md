# zen

The quiet nostr client. **Read. Nothing else.**

**Live:** https://nostr-client.github.io/zen/

![screenshot](screenshot.png)

One HTML file. Serif type, a moss accent, no counts, no buttons, no
composer — just *world* (the firehose) and *circle* (people you follow), and
conversations when you click into them.

zen is the minimal grade of the [nostr-client](https://github.com/nostr-client)
composed clients — same parts as [micro](https://nostr-client.github.io/micro/),
different page:

| grade | client | character |
|---|---|---|
| minimal | **zen** | read only, serene |
| daily | [micro](https://github.com/nostr-client/micro) | post, reply, react, profile |

The entire "reskin" is two CSS custom properties — the shared components pick
them up through shadow DOM:

```css
:root {
  --nc-font-content: "Iowan Old Style", Palatino, Georgia, serif;
  --nc-accent: #4a7d5f;
}
```

## License

AGPL-3.0-or-later

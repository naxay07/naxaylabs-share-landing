# naxaylabs-share-landing

A small, 90s-style landing page for the naxaylabs Tailscale share. It greets visitors,
shows the IP address and browser they're connecting with, and links to the services
on the share (Jellyfin, Navidrome).

> **Note:** this is for an internal project, so it might not make much sense out of
> context. It's the landing page of a reverse proxy container that's shared with my
> friends, and it's there to make the shared services easier to remember.

It started life as a Microsoft FrontPage page and was later rebuilt as a responsive
HTML page that keeps the original look.

## Works properly with Caddy

The page uses [Caddy templates](https://caddyserver.com/docs/caddyfile/directives/templates)
to show the visitor's IP address and user agent. Without Caddy (or with `templates` off),
those spots show the raw template text instead.

Minimal Caddyfile:

```
your-site {
    root * /path/to/naxaylabs-share-landing
    templates
    file_server
}
```

If another proxy sits in front of Caddy, add it to Caddy's `trusted_proxies`, or the
page will show the proxy's address instead of the visitor's.

Because Caddy processes the whole file as a template, don't write double curly braces
anywhere in `index.html` (comments included) unless they're meant as a template.

## Files

- `index.html`: the page
- `images/parchment.jpg`: background texture (from FrontPage's "Expedition" theme)
- `images/mevcut-servisler.gif`: the "Mevcut servisler:" WordArt heading
- `images/frontpage.gif`, `images/made-with-claude.png`: 88x31 footer buttons

## License

The code and original content are released into the public domain under the
[Unlicense](LICENSE). Do whatever you want with them.

Not covered by that: `images/parchment.jpg` and `images/frontpage.gif` come from
Microsoft (the FrontPage theme and the FrontPage name/logo), and the "Claude" name in
`images/made-with-claude.png` belongs to Anthropic. Those remain their owners' property.

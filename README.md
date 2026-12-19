# newdldewdl.github.io

This repository only keeps old links working. The pages that used to live at
`https://newdldewdl.github.io/flows/` moved to `https://newdldewdl.github.io/shelf/`
on 2026-12-18, when the `flows` repository was renamed to `shelf`.

- `flows/<page>` is a small page that forwards to the same page on the shelf, keeping the
  query string and the `#` part of the address (sealed cards keep their key there).
- `404.html` forwards any other `/flows/...` address the same way.

Do not create a repository named `flows` again: GitHub would then serve /flows/ from it,
and git or API calls to the old name would stop reaching `shelf`.

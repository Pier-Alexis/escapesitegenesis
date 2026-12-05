# Site-Genesis

An English-learning escape game for secondary 3 students, set in a fictional
underground research facility in northern Manitoba.

## Run on Linux

Requires Node.js 18 or newer. Set an admin password and start the built-in
server:

```bash
export ADMIN_PASSWORD='choose-a-long-unique-password'
export NODE_ENV=production
npm start
```

Open `http://127.0.0.1:3000/` for the maintenance page and
`http://127.0.0.1:3000/admin` to sign in. The admin page can edit the maintenance
title and message, with a live preview that updates as you type. Saved changes
are written to `data/site-content.json`. The app does not expose arbitrary
server files or a remote command/restart endpoint.

The server binds to `127.0.0.1` by default. For remote administration, keep it
behind a VPN or an HTTPS reverse proxy with access controls; do not expose the
admin page over plain HTTP. In production, set `NODE_ENV=production` so the
session cookie is marked `Secure`.

To restart the app, use the service manager or hosting platform that runs it.
Admin sessions expire after 30 minutes and are cleared when the process restarts.

The facility's story and setting are described in [scenario.md](scenario.md).

---
title: dokunira drive tools
---

# dokunira drive tools

Private tools used only by the owner of this site (dokunira). They are not offered to anyone else.

- **dokunira drive backup** — backs up the owner's work data from the owner's own server to the owner's own Google Drive, encrypted.
- **dokunira drive storage** — moves large files from the owner's server to the owner's Google Drive and fetches them back when needed.

Both run [rclone](https://rclone.org/) and request only the `drive.file` scope: they can access only the files they created, never the rest of the Drive.

[Privacy Policy](/drive-tools/privacy)

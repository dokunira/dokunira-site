---
title: Privacy Policy (personal Google Drive tools)
---

# Privacy Policy — personal Google Drive tools

Last updated: 2026-11-27

## What these apps are

"dokunira drive backup" and "dokunira drive storage" are private tools used only by the owner of this site (dokunira). They run [rclone](https://rclone.org/) on the owner's own server to back up the owner's files to the owner's own Google Drive, and to store and retrieve large files there. They are not offered to anyone else.

## Google user data accessed

The apps request only the `https://www.googleapis.com/auth/drive.file` scope. With this scope they can see and change only files and folders that they created themselves in the owner's Google Drive. They cannot see any other file in the Drive.

## How the data is used, stored and shared

- Data is used only to back up, store and restore the owner's own files.
- Data moves only between the owner's server and the owner's Google Drive; only the owner can access it.
- OAuth tokens are kept in rclone's configuration file on the owner's server and are not shared.
- No data is sold, shared with third parties, used for advertising or used to train AI or machine-learning models.
- The apps' use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Deleting data and revoking access

Access can be revoked at any time from the Google Account page "Third-party apps & services". Files created by the apps remain in the owner's Drive and can be deleted there.

## Contact

Via the owner's GitHub profile, [github.com/dokunira](https://github.com/dokunira). Overview of the tools: [/drive-tools](/drive-tools).

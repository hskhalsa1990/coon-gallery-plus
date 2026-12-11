# Privacy & permissions review

Coon Gallery is designed to keep your media on your device. This file lists every permission the app requests and why.

| Permission | Why it is needed |
| --- | --- |
| `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO` | Show photos and videos on Android 13+. |
| `READ_EXTERNAL_STORAGE` | Read media and folders on Android 12 (the minimum supported version). |
| `MANAGE_EXTERNAL_STORAGE` | **Optional.** Only needed to move, copy, rename or delete files in folders outside the standard media collections (for example, files in your own folders on the device). Browsing and viewing photos and videos works without it. You grant it yourself in the system settings screen, and you can revoke it there at any time. |
| `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_LOCAL_NETWORK` | Only for wireless backups to your computer on the same network, and for the optional update check. |
| `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC` | Show the progress of a sync or backup. |

## Changes in this review

- `WRITE_EXTERNAL_STORAGE` was removed. It has no effect on Android 12 and later, which is the app's minimum version, so removing it changes nothing for users.

## Data handling

- Duplicate detection reads file contents on the device only. Nothing is uploaded.
- Search metadata and the offline city database are stored and used locally.
- Backups go only to a computer you choose on your own network.

## Why "all files access" is requested

Coon Gallery is a file manager as well as a viewer. Some albums are ordinary folders on your device, not standard media collections. Android only lets an app change files there with the all-files access permission. Without it, the app still shows your media, but file operations in those folders (move, copy, rename, delete) are unavailable.

If other required permissions are missing at startup, the permissions dialog also lists this one, marked "(optional)", with a **Skip** button. Skipping it keeps the app running for photos and videos.

## Suggested follow-ups

- - Check that `ACCESS_LOCAL_NETWORK` is requested only when the sync feature is opened.

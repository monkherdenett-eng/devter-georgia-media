# devter-georgia-media

Public media files for the Devter Georgia Facebook / Instagram posts.

Instagram and Facebook download post media from a public URL, so the local Obsidian sync
(`C:\Users\monkh\dashboard-sync\georgia-cc\sync.mjs`) copies each queued post's images and videos to
`media/<post-id>/` here, pushes, and passes the commit-pinned `raw.githubusercontent.com` URLs to the
n8n workflow «Georgia Command Center (Obsidian)», which publishes them at the scheduled time.

Everything in this repository is public. Do not put anything here that is not meant to be posted.

# telekeep-cloud-config
Remote Telegram API credentials for the TeleKeep Cloud app.
The app fetches config.json at launch from the raw URL below. To rotate the key, edit config.json here in GitHub and commit — apps pick up the new key within a few minutes (CDN caching), no app update needed.
Raw URL: https://raw.githubusercontent.com/Jahid-Hossan/telekeep-cloud-config/main/config.json
Note: api_id and api_hash are the app's public credentials by design (they ship inside the app), so this repo must stay public for the app to read it without authentication. Use only the dedicated public-app pair here, never a personal one.

# HTML ENCRYPTION PRO 💗 — Render Free Web Service

Telegram bot for encrypting user-owned HTML files. It runs as a Render **Web Service** (not a Background Worker) and receives Telegram updates through a webhook.

## Features
- Requires membership in `MATRIX TRADER` before encryption actions. If a user leaves, their next encryption action is denied.
- Accepts `.html` and `.htm` files up to 18 MB through Telegram.
- **AES-256-GCM:** password-derived key using scrypt, random salt and nonce, authenticated encryption.
- **EMOJI:** same AES-256-GCM encryption, with the encrypted envelope represented as emoji. Emoji is encoding, not a separate cipher. Emoji mode input limit is 1 MB because the output expands substantially.
- Sends encrypted output to the user and, with notice in `/start`, to the configured owner along with Telegram ID, username, file name and mode.
- Does not send the original HTML or password to the owner. Password is used transiently for encryption and is not logged or stored.
- `GET /` and `GET /health` provide HTTP health responses for Render.

## Deploy to Render Free
1. Create a Telegram bot with `@BotFather` and copy its token.
2. Add the bot as an **administrator** in `MATRIX TRADER` (`-1003636772569`) so Telegram permits membership checks.
3. Push the contents of this project folder to a GitHub repository. Do not commit `.env` or your bot token.
4. In Render choose **New + → Web Service**, connect the GitHub repository, and select the Free instance type.
5. Set:
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Health Check Path: `/health`
6. Add environment variables:
   - `BOT_TOKEN` = token from BotFather
   - `OWNER_ID` = `8959111543`
   - `CHANNEL_ID` = `-1003636772569`
   - `CHANNEL_URL` = `https://t.me/MATRIX_TRADER777`
   - `WEBHOOK_SECRET` = a long random string containing only letters, numbers, `_` or `-` (Render Blueprint can generate this automatically)
7. Deploy. Render sets `RENDER_EXTERNAL_URL`; the app uses it to register the Telegram webhook automatically.
8. Open `https://your-service-name.onrender.com/health`, then open the Telegram bot and send `/start`.

## Free-plan notes
- Render Free Web Services can spin down after inactivity; the first request after sleep may take around a minute.
- A sleeping service may delay Telegram bot replies until Render wakes it. Do not use an external keep-alive pinger to evade provider limits.
- Free instances have limited monthly instance hours and resources. See Render's current pricing/docs before deployment.
- This app keeps a pending uploaded HTML file in process memory while waiting for the password; a restart clears the pending session.

## Security notes
- No encryption is literally impossible to crack. Use a long, unique password and keep it private.
- AES-GCM protects confidentiality and detects tampering; it does not make a browser-ready HTML file impossible to inspect once decrypted and opened.
- Bot processing requires downloading the file from Telegram to the server. Users should upload only files they own or are authorized to process.
- Owner receives ciphertext and activity details, not plaintext HTML or the password.
- Password message deletion is best-effort; Telegram may not always permit deletion.
- This package currently provides encryption output; a compatible decryptor is needed to restore the original HTML.

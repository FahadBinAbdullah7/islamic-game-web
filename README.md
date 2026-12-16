# Arafah: Dhikr, Dua & Tasbih — website

Product page, privacy policy and the web version of the Arafah app.
Live at https://arafah-dhikr-dua-tasbih.vercel.app/ (deployed on Vercel).

- `/` — product page
- `/privacy.html` — privacy policy (linked from Google Play)
- `/app/` — the web app (works on iPhone: Safari → Share → Add to Home Screen)

The web app is exported from the main app repository with
`WEB_BASE=/app npx expo export --platform web`; `vercel.json` sends links inside `/app/` to the app.

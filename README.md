# Arafah Path: Dhikr & Dua — website

Product page, privacy policy and the web version of the Arafah Path app.
Live at https://arafah-dhikr-dua-tasbih.vercel.app/ (deployed on Vercel).

- `/` — product page
- `/privacy.html` — privacy policy (linked from Google Play)
- `/app/` — Play on phone: the web version of the app, in any phone browser

The web app is exported from the main app repository with
`WEB_BASE=/app npx expo export --platform web`; `vercel.json` sends links inside `/app/` to the app.

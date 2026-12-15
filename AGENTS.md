# AI-regler for TestWebApk2

- **Sprog:** Alle svar, PR-beskrivelser, kommentarer og app-UI skal være på **dansk**. Brug kommatal med `,` og datoformatet `dd/mm tt:mm`.
- **Versionsstyring:** Opdatér `kAppVersion` ved ændringer i appen. `BUILD_TAG` sættes automatisk af GitHub Actions (`yymmddx`).
- **Sikkerhed:** Indsæt aldrig API-nøgler, secrets, tokens eller passwords i kildekoden. Supabase-værdier leveres via `--dart-define` fra GitHub Repository Secrets (`SUPABASE_URL` og `SUPABASE_ANON_KEY`).
- **Database:** Kør aldrig automatiske SQL-migrationer eller ændringer i databasen. Eventuelle SQL-forslag dokumenteres og skal køres manuelt i Supabase SQL Editor før merge.
- **GitHub Pages & APK:** Web-byg bruger `--base-href /TestWebApk2/` og publiceres til `gh-pages`. Release-APK bygges som `app-release.apk` og udgives via GitHub Actions.

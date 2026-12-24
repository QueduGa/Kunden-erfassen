# Neukunden erfassen

Cloudflare Worker, erreichbar unter **https://fk-d.app/neu-kunden-erfassen**.
Stand: Grundgerüst mit Platzhalterseite (`src/seite.html`).

## Deployment

Jeder Merge auf `main` deployt automatisch über die Cloudflare-Git-Anbindung.
Build-Befehl leer lassen, Deploy-Befehl: `npx wrangler deploy`.
Die Route `fk-d.app/neu-kunden-erfassen*` steht in `wrangler.jsonc`.

## Lokale Entwicklung

```
npm install
npx wrangler dev
# → http://localhost:8787/neu-kunden-erfassen/
```

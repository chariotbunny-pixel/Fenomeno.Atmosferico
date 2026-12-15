# Che Fenomeno Atmosferico Sei? (GitHub Pages + PWA Installabile)

Questo pacchetto contiene tutti i file pronti per essere caricati direttamente nella root del branch `main` della repository `Fenomeno.Atmosferico`.

## File inclusi
- `index.html`: l'applicazione completa con meta tag PWA e registrazione del Service Worker.
- `manifest.webmanifest`: configurazione per l'installazione come app su Android, iOS e Desktop.
- `sw.js`: Service Worker per il funzionamento 100% offline e l'aggiornamento automatico della cache.
- `icons/`: icone app (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `icon.svg`).
- `.nojekyll`: evita elaborazioni superflue di GitHub Pages.

## Come pubblicare su GitHub Pages
1. Estrai il contenuto dello ZIP nella root del branch `main` della repository (sostituendo eventuali vecchi file).
2. Su GitHub vai su **Settings → Pages**.
3. Sotto **Build and deployment → Source**, seleziona **Deploy from a branch**, scegli **main** e **/ (root)**, poi clicca **Save**.
4. Apri `https://chariotbunny-pixel.github.io/Fenomeno.Atmosferico/` e usa **Installa app** (su Chrome/Android/Desktop) oppure **Condividi → Aggiungi alla schermata Home** (su Safari/iOS).

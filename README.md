# robertoluttino-it

La pagina personale di Roberto Luttino, robertoluttino.it: lavoro, passioni e
collegamenti agli altri siti.

## Lavorare in locale

```bash
python3 -m http.server 8180 -d docs   # http://localhost:8180/
```

Una pagina sola, scritta a mano, senza build. Identità propria: non usa il
marchio MindContact, lo cita e lo linka.

## Motori di ricerca e assistenti AI

Tutto scritto a mano, come la pagina: quando cambia un testo, aggiorna anche
questi file.

- `docs/index.html`, `docs/en/index.html`: title, description, canonical,
  hreflang, Open Graph (`og:type` profile) e Twitter card con
  `docs/assets/og.jpg` (1200×630), e un blocco JSON-LD con `Person` e
  `ProfilePage`. L'id `https://robertoluttino.it/#person` e quello di
  MindContact (`https://www.mindcontact.net/#organization`) sono gli stessi
  negli altri siti: non cambiarli.
- `docs/llms.txt`: la pagina riassunta in testo per gli assistenti AI
  ([llmstxt.org](https://llmstxt.org/)).
- `docs/sitemap.xml` (le due lingue con gli hreflang) e `docs/robots.txt`.
- `docs/404.html`: pagina di errore di GitHub Pages, noindex, link assoluti.

## Pubblicazione

GitHub Pages dal ramo `main`, cartella `docs/`: ogni push su `main` va online
da solo. Il dominio è in `docs/CNAME` (`robertoluttino.it`); `docs/.nojekyll`
fa servire i file così come sono.

DNS (Cloudflare, solo DNS): `robertoluttino.it` con i record A di GitHub
Pages, `www` in CNAME verso `MindContact.github.io` (GitHub lo reindirizza al
dominio senza `www`).

Nessun indirizzo email nelle pagine.

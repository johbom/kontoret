# Kontoret

En fristående, lättläst kontorsapp med sex delar:

- **Skriv** — textredigerare med uppläsning, diktering, PDF och Word.
- **Bildspel** — sidor med text och bild, visning i helskärm.
- **Almanacka** — dagsvy med veckodagsfärger, veckovy, egna bilder, möteslänkar och kalenderfil (.ics).
- **Gravyr** — gravyrkort för laser, SVG i millimeter.
- **Kalkylator** — stora knappar och siffror i den storlek man vill, historik, räknesätt som kan döljas, svaret läses upp.
- **Inställningar** — röst, färger, språk (svenska/engelska), styrning med brytare eller ögon.

Appen har uppläsning, läs vid muspekare (Alt+P läser upp eller stoppar) och
styrning med en eller två brytare eller med ögonen. Knapparna är minst 44 px,
fokusringen syns tydligt och `prefers-reduced-motion` följs. Allt ryms utan att
skrolla på 1024×768.

**Diktering** finns där man skriver: i Skriv (Alt+M), Bildspel, Gravyr och i
almanackans bokning. Den använder webbläsarens taligenkänning (Chrome, Edge,
Safari; inte Firefox) och behöver internet, eftersom webbläsaren skickar ljudet
till Google, Microsoft eller Apple. Säg ”punkt”, ”kommatecken”, ”frågetecken”,
”utropstecken”, ”kolon”, ”ny rad” eller ”nytt stycke” för tecken.

Allt sparas i webbläsaren (`localStorage` med nycklar `kt-…` och IndexedDB
`kontoret`). Inget skickas någonstans, utom ljudet vid diktering.

Appen finns på **https://logopedhakan.github.io/kontoret/** och kan
installeras som en app (PWA). Den fungerar utan internet.

## Utveckla

Inga beroenden och inget byggsteg: öppna mappen med en enkel webbserver.
Testerna kör med Node:

```bash
node tests/kontoret.js
```

Höj `VERSION` i `sw.js` vid varje ändring och lägg nya filer i `CORE` där.
Testerna kontrollerar att alla filer finns med.

Koden kommenteras på engelska; gränssnittet är på svenska med en engelsk
översättning (`data-en`, `data-en-title`, `data-en-label`, `data-en-ph`, `data-en-tip`).

Varje push till `main` publiceras med GitHub Pages när testerna går igenom
(`.github/workflows/pages.yml`).

Kontoret började i [Blissverktyg](https://github.com/logopedhakan/Blissverktyg)
och flyttades hit med sin historik.

---

*English:* Kontoret ("the office") is a standalone, easy-to-read office app —
writing, slideshow, calendar, engraving tags and a calculator — with read-aloud,
dictation, switch and eye control. Plain JavaScript, no build step, works offline.
Licence: code and pictures CC BY 4.0 (AnyCom AB), typeface SIL OFL 1.1 — see `LICENSE`.

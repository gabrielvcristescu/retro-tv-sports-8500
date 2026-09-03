## v1.5.2 — 2026-09-03

- Iconul emoji pentru „Nume jucători” a fost înlocuit cu un simbol vectorial alb, cu contrast constant pe toate platformele.
- Butonul „Nume jucători” are acum un contrast discret mai bun în toolbar.
- Cache-ul PWA a fost incrementat la v1.5.2.

## v1.5.1 — 2026-09-03

- Etichetele cu numele jucătorilor au contrast mai bun și sunt mai ușor de citit peste teren.
- Click/tap pe numele unui jucător deschide direct dialogul „Nume jucători”.
- Etichetele sunt accesibile și din tastatură cu Enter sau Space.
- Cache-ul PWA a fost incrementat la v1.5.1.

## v1.5 — Nume de jucători și terminologie uniformă
- Etichetele temelor retro sunt uniformizate: „Alb-negru”, „Verde” și „Chihlimbar”.
- Numele pentru Jucător 1, Jucător 2 și Computer pot fi editate dintr-o fereastră dedicată.
- Numele sunt salvate local în browser și apar pe tabelă, în comenzile tactile și în mesajul de câștig.
- Dialogul de nume se închide cu X, Escape sau click/tap în afara lui și oferă revenire la valorile implicite.

# Changelog

## v1.4.1

- Fereastra „Despre” poate fi închisă prin butonul ×, tasta Escape sau click/tap pe fundalul din afara panoului.
- Toate butoanele au acum tooltip-uri native (`title`); butoanele Pauză/Continuă, Sunet și Fullscreen își actualizează tooltip-ul după stare.
- Au fost adăugate etichete `aria-label` butoanelor iconice pentru accesibilitate.

## v1.4

- Proiectul este acum PWA instalabil, cu manifest, service worker și iconuri 192/512.
- După prima încărcare prin HTTPS/localhost, aplicația poate funcționa offline.
- Setările sunt salvate în `localStorage`: tema, rastrul, dificultatea, modul de joc, 1/2 jucători și sunetul.
- Scorul și partida în curs nu sunt persistate.
- Secțiunea „Despre” îl menționează explicit pe **Makasiar Adam** ca inspirație vizuală pentru varianta Modern neon.
- A fost făcut un audit de cod: eliminate CSS-urile CRT suprapuse, tema veche `bw`, animația abandonată de baleiaj și funcția JavaScript CRT nefolosită.
- `index.html` a fost redus semnificativ fără schimbarea mecanicii jocului.

## 1.3.1

- Numele autorului a fost corectat la **Gabriel Valentin Cristescu**.
- Secțiunea „Despre” menționează acum separat inspirația vizuală a temei **Modern neon**: filmulețul de pe Facebook folosit ca reper.

## v1.3

- Casetele scorurilor sunt mai transparente, în special pe mobil, pentru a nu ascunde mingea.
- Panoul „Despre” a fost extins: prezintă proiectul, autorul, inspirația, tehnologia și licența.
- Rastrul „Pronunțat” este acum vizibil clar pe ecrane moderne cu densitate mare de pixeli.
- Rastrul „Discret” rămâne subtil, iar „Oprit” elimină complet stratul de scanlines.

## v1.0.3

- Efectul CRT a fost redus: scanline-urile sunt acum mai subtile.
- Dungile nu mai acoperă agresiv cifrele, paletele și mingea.
- Vignette-ul și reflexia de sticlă au fost reduse.

## v1.0.2

- Scanline-urile CRT sunt desenate direct în canvas, peste teren, palete, minge și scor.
- Efectul CRT rămâne vizibil și după apăsarea butonului „Pornește jocul”.
- CSS-ul rămâne doar pentru ramă, curbură, scanlines suplimentare și reflexie.

## v1.0.1

- Tema implicită este **CRT alb-negru curbat**.
- Efect CRT mai vizibil: scanlines mai puternice, vignette, colțuri mai rotunjite și reflexie de sticlă.
- **Monocrom curat** rămâne fără scanlines, fără vignette și fără efect CRT.

## v1.0.0

Prima versiune pregătită pentru GitHub.

## v1.4.2
- Fullscreen now always exposes an in-arena Start/Pause/Continue control.
- Entering fullscreen before a match starts restores the start overlay if it was previously closed.

# Retro TV Sports 8500

**Retro TV Sports 8500** este o colecție retro interactivă și o omagiere modernă adusă jocurilor TV clasice din anii '70, bazate pe celebra arhitectură de microcipuri **AY-3-8500**.

Proiectul rulează integral în browser, fără backend, fără pași de compilare (build steps) și fără biblioteci externe. Jocul rămâne concentrat în `index.html`, iar fișierele PWA (`manifest.webmanifest`, `service-worker.js` și iconurile) permit instalarea și utilizarea offline după prima încărcare.

![Retro TV Sports 8500](screenshots/screenshot1.png)

\---

## Autor și inspirație

Proiect conceput și programat de **Gabriel Valentin Cristescu**. Mecanica retro pornește de la jocurile TV bazate pe familia AY-3-8500, iar aspectul **Modern neon** pornește de la un filmuleț publicat pe Facebook de **Makasiar Adam**. Conceptele lui sunt prezentate în filme, nu ca jocuri disponibile pentru a fi jucate; proiectul de față este o reinterpretare independentă.

## 🎮 Moduri de joc incluse

* **Tennis** — Clasicul simulator de tenis în 2 palete.
* **Soccer** — Dinamică în 4 palete, unde atacanții sunt poziționați avansat în terenul advers.
* **Soccer 5** — O variantă extinsă de fotbal cu 5 palete pentru o defensivă sporită a jucătorului doi.
* **Squash** — Ambii jucători poziționați în partea dreaptă, lovind alternativ spre peretele din stânga.
* **Practice** — Mod de antrenament de tip Squash cu o singură paletă pentru îmbunătățirea reflexelor.

\---

## 🖥️ Teme vizuale \& Randare

* **Modern Neon:** prezentare modernă 16:9, cu strălucire, dâră de mișcare și particule la impact.
* **Alb-Negru:** interpretare monocromă retro pe ecran drept.
* **Verde:** interpretare inspirată de monitoarele cu fosfor verde.
* **Chihlimbar:** interpretare inspirată de monitoarele amber.
* **Rastru separat:** efectul de scanlines poate fi Oprit, Discret sau Pronunțat, independent de tema cromatică.
* Pe desktop toate cele patru teme folosesc aceeași geometrie **16:9**. Pe mobil geometria se adaptează orientării pentru a folosi mai bine spațiul disponibil.

## 🕹️ Comenzi \& Control

Jocul detectează automat platforma și adaptează modul de control.

### Pe Desktop (Tastatură)

* **Jucătorul 1:** Tastele `W` (Sus) / `S` (Jos)
* **Jucătorul 2 / Computer:** Tastele `↑` (Sus) / `↓` (Jos)
* **Pauză / Continuare:** Tasta `Space`

### Pe Mobil / Tabletă (Ecran Tactil)

* **Control:** glisare verticală relativă în cele două jumătăți ale terenului. Degetul poate porni mai departe de paletă, iar aceasta urmărește deplasarea verticală fără să fie acoperită de deget.
* În portret terenul folosește o geometrie mai înaltă, iar în landscape se dimensionează după înălțimea disponibilă pentru a încăpea complet în ecran.

\---

## ⚙️ Caracteristici Tehnice

* **Inteligență Artificială adaptivă:** Bot integrat pentru modul Single Player, cu 3 niveluri distincte de dificultate (Ușor, Normal, Greu).
* **Fizică de coliziune continuă:** Algoritm optimizat de detecție a coliziunilor pentru a preveni trecerea mingii prin palete la viteze mari.
* **Sinteză audio nativă:** Sunete retro simple (square-wave și noise) generate programatic prin Web Audio API, fără fișiere audio externe.
* **Interpretare retro:** temele monocrome schimbă randarea mingii, paletelor și scorului, fără a imita carcasa unui televizor.
* **PWA:** aplicația poate fi instalată dintr-un browser compatibil și poate funcționa offline după prima încărcare.
* **Setări persistente:** tema, rastrul, dificultatea, modul de joc, numărul de jucători, sunetul și numele pentru Jucător 1, Jucător 2 și Computer sunt salvate local în browser. Scorul și partida în curs nu sunt salvate.

\---

## 🚀 Rulare locală \& instalare

Pentru joc simplu, `index.html` poate fi deschis direct în browser.

Pentru a testa instalarea PWA și funcționarea offline, pagina trebuie servită prin **HTTPS** sau `localhost`. De exemplu, din directorul proiectului:

```text
python -m http.server 8000
```

Apoi deschide `http://localhost:8000/`. Pe GitHub Pages condiția HTTPS este deja îndeplinită.

\---

## Licență

MIT License · © 2026 Gabriel Valentin Cristescu


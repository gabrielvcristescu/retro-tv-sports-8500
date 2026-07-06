# Retro TV Sports 8500

**Retro TV Sports 8500** este o colecție retro interactivă și o omagiere modernă adusă jocurilor TV clasice din anii '70, bazate pe celebra arhitectură de microcipuri **AY-3-8500**. 

Proiectul rulează în întregime direct în browser, fiind integrat într-un singur fișier HTML portabil — fără server, fără pași de compilare (build steps) și fără dependențe sau biblioteci externe.

---

## 🎮 Moduri de joc incluse

* **Tennis** — Clasicul simulator de tenis în 2 palete.
* **Soccer** — Dinamică în 4 palete, unde atacanții sunt poziționați avansat în terenul advers.
* **Soccer 5** — O variantă extinsă de fotbal cu 5 palete pentru o defensivă sporită a jucătorului doi.
* **Squash** — Ambii jucători poziționați în partea dreaptă, lovind alternativ spre peretele din stânga.
* **Practice** — Mod de antrenament de tip Squash cu o singură paletă pentru îmbunătățirea reflexelor.

---

## 🖥️ Teme vizuale & Randare

* **🎛️ Modern Neon:** Modul implicit cu un raport de aspect modern (16:9), efecte vibrante de strălucire, dâră de mișcare și particule la impact.
* **📺 CRT Alb-Negru:** Simulare curbată de ecran CRT retro, linii de scanare și contrast specific televizoarelor vechi.
* **🍏 CRT Fosfor Verde:** Efect nostalgic bazat pe emisia fosforului verde dintr-un monitor clasic de computer.
* **🥞 CRT Chihlimbar (Amber):** Atmosfera caldă a monitoarelor cu fosfor chihlimbar (amber).
* **⬜ Monocrom Curat:** Un mod minimalist alb-negru pur, fără artefacte CRT sau reflexii.

---

## 🕹️ Comenzi & Control

Jocul detectează automat platforma și adaptează modul de control.

### Pe Desktop (Tastatură)
* **Jucătorul 1 (P1):** Tastele `W` (Sus) / `S` (Jos)
* **Jucătorul 2 (P2 / Bot):** Tastele `↑` (Sus) / `↓` (Jos)
* **Pauză / Continuare:** Tasta `Space`

### Pe Mobil / Tabletă (Ecran Tactil)
* **Control:** Glisare verticală în cele două jumătăți ale terenului. Părțile de control sunt alocate intuitiv pentru stângaci/dreptaci în funcție de modul ales.

---

## ⚙️ Caracteristici Tehnice

* **Inteligență Artificială adaptivă:** Bot integrat pentru modul Single Player, cu 3 niveluri distincte de dificultate (Ușor, Normal, Greu).
* **Fizică de coliziune continuă:** Algoritm optimizat de detecție a coliziunilor pentru a preveni trecerea mingii prin palete la viteze mari.
* **Sinteză audio nativă:** Sunete retro simple (square-wave și noise) generate programatic prin Web Audio API, fără fișiere audio externe.
* **Fidelitate Retro:** Trecerea la o temă CRT schimbă automat raportul de aspect în 4:3, transformă mingea în formă pătrată, dezactivează efectele moderne și folosește scorul clasic format din segmente.

---

## 🚀 Rulare Locală & Instalare

1. Descarcă sau clonează repository-ul.
2. Deschide fișierul principal într-un browser modern:
   ```text
   index.html
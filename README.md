# Foresta

**Unde se taie pădurea în 2026.** Foresta e o aplicație web care pune pe harta României tăierile de pădure planificate pentru 2026 și le compară cu zonele protejate: situri Natura 2000, parcuri naționale, păduri virgine și păduri UNESCO.

🌲 **Demo live:** [forestra.vercel.app](https://forestra.vercel.app)

> *English:* Foresta is an interactive web app that maps Romania's planned 2026 logging permits and checks them against protected areas (Natura 2000, national parks, virgin and UNESCO forests). It includes a 2D map with per-permit details, a county pressure score, a 3D view built on real terrain with a simulation of trucks carrying timber to depots, and plain-language statistics pages. Built during the ZebraHack 4.0 hackathon with plain HTML, CSS and JavaScript, MapLibre GL JS and Three.js.

![Pagina principală](./assets/readme/acasa.jpg)

## Ce face

### Hartă interactivă

25.573 de tăieri cu contur exact, colorate după zona în care cad: roșu dacă ating o zonă unde tăierea nu e permisă, galben dacă sunt într-o zonă protejată cu condiții, gri dacă sunt în afara zonelor protejate. Fiecare tăiere are o fișă cu volumul, speciile, felul tăierii și zonele protejate pe care le atinge. Se poate filtra după specie, volum și fel de tăiere, iar fundalul poate fi hartă sau satelit.

![Harta tăierilor](./assets/readme/harta.jpg)

### Presiunea pe județe

Fiecare județ primește un scor din trei surse: lemnul tăiat în zone protejate, lemnul scos la vânzare din zone protejate și traseele GPS ale camioanelor care trec prin ele. Din județ se coboară la zonele cele mai afectate.

![Presiunea pe județe](./assets/readme/judete.jpg)

### Relief real în 3D

Pentru fiecare zonă afectată se construiește un bloc de 12 × 12 km din date reale de altitudine, cu traseele GPS ale camioanelor care trec prin el.

![Relief 3D](./assets/readme/relief.jpg)

### Sectorul 3D

O simulare a drumului lemnului: arbori tăiați, camioane colorate și depozite puse în direcția în care merg camioanele reale din zonă. Volumul de lemn e cel real.

![Sector 3D](./assets/readme/sector.jpg)

### Arii protejate, Semnale, Statistici

Trei pagini care explică datele pe înțeles, cu grafice și tabele: cât lemn se taie în fiecare tip de zonă protejată, ce tăieri merită verificate și cum arată tăierile după specie, lună și proprietar.

![Statistici](./assets/readme/statistici.jpg)

## Cifre din date

- **161.572** de acte de tăiere (APV) pentru 2026, cu **25,7 milioane m³** de lemn
- **42%** din lemnul cu loc cunoscut se taie în zone protejate
- **54** de tăieri ating zone unde tăierea nu e permisă și sunt marcate ca semnale de verificat

Un semnal nu înseamnă o tăiere ilegală. Toate APV-urile sunt autorizații oficiale, iar un semnal e doar un motiv să verifici tăierea mai atent.

## Tehnologii

- **HTML, CSS și JavaScript simplu**, fără framework și fără pas de build
- **[MapLibre GL JS](https://maplibre.org/)** pentru harta 2D, straturile vectoriale și harta județelor
- **[Three.js](https://threejs.org/)** pentru blocul de relief și sectorul 3D, randate într-un strat personalizat al hărții
- Grafice făcute direct în HTML și CSS, fără bibliotecă de grafice
- Temă deschisă și închisă, design adaptat pentru telefon

## Surse de date

- **ZebraHack Data API**: actele de tăiere (APV) 2026, partizile scoase la vânzare de Romsilva, traseele GPS ale camioanelor și straturile de zone protejate
- **OpenFreeMap / OpenStreetMap** pentru harta de bază
- **EOX Sentinel-2 cloudless** pentru imaginea din satelit
- **AWS Terrain Tiles** pentru altitudine
- **Unsplash** pentru fotografia de pe prima pagină

## Pornire locală

Site-ul e static, deci merge cu orice server local:

```bash
npx serve .
```

sau

```bash
python -m http.server 8000
```

Apoi deschide `http://localhost:8000` (sau adresa afișată de `serve`).

## Echipa

Proiect făcut la **ZebraHack 4.0** (Facultatea de Automatică și Calculatoare, Universitatea POLITEHNICA București, 12 decembrie 2026), tema „Tăieri și zone protejate”.

- Cujbă Alexandru
- Gugoașă Marius
- Darius Andrei Galben

Prezentarea proiectului: [Forestra_Prezentare_ZebraHack.pptx](./Forestra_Prezentare_ZebraHack.pptx)

## Licență

Codul e publicat sub licența [PolyForm Noncommercial 1.0.0](./LICENSE). Îl poți citi, studia, modifica și folosi pentru proiecte personale, educaționale sau de cercetare, cu condiția să păstrezi numele autorilor. **Nu ai voie să-l folosești în scop comercial**, adică să-l vinzi, să-l incluzi într-un produs plătit sau să câștigi bani din el, fără acordul scris al autorilor.

Datele, hărțile de bază, imaginile din satelit și fotografia de pe prima pagină aparțin surselor lor și au propriile condiții de folosire.

Copyright © 2026 Cujbă Alexandru, Gugoașă Marius, Darius Andrei Galben

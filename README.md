# RPRO – webová prezentace (tým 4)

Příprava realizace hrubé stavby RD ARKADA 4, Nová Seninka. Předmět 122RPRO, ČVUT, ZS 2026/27.

Jedna stránka `index.html`. Bez buildu. Nasazení: GitHub Pages přes GitHub Actions (`.github/workflows/pages.yml`).

## Spuštění lokálně

```
python3 -m http.server 8765
```

Potom otevři `http://localhost:8765`.

## Ovládání

- `→`, mezerník, Enter: další krok
- `←`: zpět
- `F`: celá obrazovka
- `Home`: úvod

## Úpravy obsahu

Kroky prezentace jsou v `index.html` v poli `KROKY`. Videa jsou ve složce `video/`, obrázky v `img/`, data pro mapu v `data/`.

## Zdroje dat

- Ortofoto a katastrální mapa: WMS ČÚZK, CC BY 4.0
- Pohled z vesmíru: NASA GIBS, Blue Marble
- Mapová knihovna: MapLibre GL JS (načítá se z unpkg.com, potřebuje internet)

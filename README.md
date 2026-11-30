# Шымкент: киелі және тарихи орындар (демо)

Статикалық сайт, сервер мен build қажет емес.

- `index.html` — 3D карта және орындар гиді (MapLibre + OpenFreeMap)
- `admin.html` — орындарды қосу, өзгерту, жою (демо: деректер браузерде сақталады)
- `places-base.js` — бастапқы орындар
- `stats.js` — сол жақтағы статистика сандары (өзгертуге болады)
- `qr.html` — стендтерге арналған QR-кодтар (басып шығаруға)
- Нысанға тікелей сілтеме: `index.html?p=<id>`, мысалы `?p=dendropark`

## Іске қосу
- Netlify: Add new site, Import from Git, Build command бос, Publish directory `.`
- Vercel: New Project, Framework Preset `Other`, Build command бос, Output directory бос
- Жергілікті: `python3 -m http.server 8000`, содан кейін http://localhost:8000

Карта деректері: © OpenStreetMap contributors, OpenFreeMap.

# PROJEKT – beosztas

> Vázlat a projektvezető ügynöktől (2026-12-08). A kiadás definícióját JT hagyja jóvá. Ez a repó **csak jóváhagyással** merge-elhető, automatikus merge itt nincs.

## Mi ez

A README szerint a repó egy statikus **beosztás- és munkaidő-nyilvántartó** (`/index.html`). A dolgozók és a havi beosztás adatai nem itt vannak: belépéskor egy GitHub fine-grained hozzáférési kulccsal a privát `beosztas-adat` repó `data.json` fájljából töltődnek be, és oda is mentődnek.

A repóban mellette egy másik termékcsalád is él, a **MaEste / PLAYIT** filmválasztó. Az elmúlt hetek commitjainak döntő része ezt érinti:

| Mappa | Mi ez | Állapot |
| --- | --- | --- |
| `/` (`index.html`) | Beosztás és munkaidő: havi tábla, összesítő, dolgozók, beállítások, XLSX-export, belépési link és QR-kód megosztás | A README szerint ez a fő termék. Utolsó módosítás: 2026-11-11 |
| `maeste/` | MaEste filmválasztó (swipe, kedvencek, páros szoba, mentés és visszatöltés), külső API-val | Alapkód, a többi PLAYIT-változat is ezt tölti be |
| `b/` | A `maeste/` másolata `maeste.b.*` tároló-kulcsokkal (teszt- vagy B-változat) | Párhuzamos másolat |
| `maeste-test/` | `maeste/` + mobil- és retro-telefon rétegek | Teszt |
| `playit2/` | PLAYIT 2: `maeste/` + katalógus, mozis belépés, swipe-javítás, service worker | Ezen folyik a munka (2026-11-26-ig) |
| `playit-tv/` | PLAYIT TV Edition (VIDAA / Hisense TV), távirányítós navigációval | TV-áruházas beküldés vázlata: `playit-tv/vidaa/` |

❓ JT döntése: melyik a fő termék ebben a repóban, a beosztás vagy a PLAYIT 2? Szétválasszuk-e a PLAYIT/MaEste mappákat külön repóba? Az alábbi kiadási definíció a README alapján a **beosztásra** szól, a PLAYIT-re külön blokk van.

## Kiadás definíciója (vázlat, JT jóváhagyására vár)

### Beosztás (`/index.html`)

- [ ] Elérhető GitHub Pagesen: `https://jtdevzero.github.io/beosztas/`
- [ ] Betölt konzolhiba nélkül mobilon (390px) és asztalon (1440px+); a CDN-ről jövő XLSX és QR könyvtár betölt
- [ ] Belépés érvényes kulccsal működik; érvénytelen vagy visszavont kulcsnál érthető magyar hibaüzenet jelenik meg, a felület nem fagy le
- [ ] Fő út végigjárható: belépés → dolgozó felvétele → havi tábla kitöltése (festés) → összesítő számai helyesek → mentés („Mentve” állapot) → újratöltés után az adat megvan
- [ ] Két böngészőből párhuzamosan szerkesztve nincs adatvesztés (409-es ütközéskezelés működik)
- [ ] Mentési hibánál a felhasználó nem veszít adatot csendben (lásd az Ismert hibák 1. pontját)
- [ ] Minden localStorage/sessionStorage-hozzáférés try/catch-ben van (jelenleg teljesül)
- [ ] Az XLSX-export megnyílik Excelben, és a számai egyeznek az összesítővel
- [ ] Mobilon a havi tábla vízszintesen görgethető, a cellák koppintással szerkeszthetők
- [ ] A tábla 1920px-en is olvasható. ❓ JT döntése: kell-e TV-nézet vagy távirányítós navigáció a beosztáshoz? (Valószínűleg nem.)
- [ ] ❓ JT döntése: elfogadható-e, hogy a hozzáférési kulcs a böngészőben (localStorage) és a megosztott linkben (`#k=`) utazik, vagy kell rövidebb élettartamú, csak olvasási kulcs az üzletvezetőnek?
- [ ] ❓ JT döntése: a munkaidő-számítás szabályai (éjszakai, vasárnapi, ünnepnapi órák, keret, 12 óra feletti műszak) megfelelnek-e a valós munkajogi elvárásoknak? Ezt a kódból nem lehet eldönteni.

### PLAYIT 2 / PLAYIT TV (ha JT ezt is kiadási célnak tekinti)

- [ ] `playit2/` betölt konzolhiba nélkül 390px-en és asztalon; a swipe egérrel, érintéssel és iOS webview-ban is működik
- [ ] `playit-tv/` 1920px-en olvasható, nyilakkal és Enterrel bejárható, a Vissza gomb működik
- [ ] A fő út (belépés → szűrés → 3 szavazás → visszavonás → kedvencek) végigjárható
- [ ] ❓ JT döntése: a `maeste/`, `b/` és `maeste-test/` közül melyik marad meg? Kell-e mindhárom élesben?
- [ ] ❓ JT döntése: beküldjük-e a VIDAA-áruházba (`playit-tv/vidaa/submission-draft.json`, jelenleg `draft-not-submitted`)?

## Hátralévő lépések

Prioritás szerint. Mindegyik egy PR-nyi méretű.

1. **(Fontos hiba) Beosztás: a nem mentett módosítások ne vesszenek el.** Ha a mentés nem sikerül (lejárt kulcs, hálózati hiba), a sorban álló változások jelenleg csak memóriában vannak, mégis azt írjuk, hogy „ebben a böngészőben maradnak”. Megoldás: a `pendingOps` eredményét (vagy a teljes állapotot) helyi piszkozatként menteni, és újratöltés után felajánlani. Új localStorage-kulcsot vezet be, ezért ez úgyis jóváhagyásos.
2. **(Kiadást blokkoló) Független QA a beosztásra:** mobil, asztal, fő út, ütközéskezelés, XLSX-export. Az eredmény menjen ebbe a fájlba.
3. **(Kiadást blokkoló, ❓ döntés után) Repó szétválasztása vagy rendbetétele:** a PLAYIT/MaEste mappák külön repóba költözése, vagy legalább README-szakasz arról, mi hol él.
4. **(Fontos hiba) `playit-tv/`: a halott `sw.js` rendezése.** Sehol nincs regisztrálva, és régi verziójú fájlokat (`tv.css?v=1`, `tv.js?v=1`) tenne gyorsítótárba. Törölni kell, vagy regisztrálni frissített listával.
5. **(Fontos) PLAYIT: automatikus smoke teszt** a belépésre, a szavazásra, a visszavonásra és a swipe-ra (a `maeste/AUDIT-2026-11-22.md` P0 pontja). A `playit2/swipe-test.html` kiindulásnak jó.
6. **(Csiszolás) Beosztás: hozzáférhetőség és billentyűzetes kezelés** a havi táblában (fókusz, Enter/Escape a felugró szerkesztőben).
7. **(Csiszolás) PLAYIT: a `b/app.js` és a `maeste/app.js` közel azonos másolatának megszüntetése** (közös kód, kulcselőtag paraméterrel).

## Ismert hibák

Még nincs független QA. A kód átnézésekor ezeket láttam:

1. `index.html:362`: lejárt kulcsnál vagy jogosultsági hibánál az üzenet azt állítja, hogy „a nem mentett módosítások addig ebben a böngészőben maradnak”. A `pendingOps` (`index.html:335`) viszont csak memóriában él, oldal-újratöltéskor elvész. A `beforeunload` figyelmeztetés (`index.html:373`) csak részben véd.
2. `index.html:693`, `index.html:716–718`: a GitHub hozzáférési kulcs a „Megjegyzés” opcióval localStorage-ba kerül (`bz_token`), és a megosztó link URL-hashben viszi (`#k=`). A kód betöltés után törli a címsorból, de a link chat-előzményekben megmarad. Ez tudatos tervezési döntésnek tűnik, de biztonsági kockázat (lásd ❓ a kiadási definícióban). A repóban kulcsérték nincs.
3. `playit-tv/sw.js`: nincs regisztrálva, és elavult cache-listát tartalmaz.
4. `playit2/catalog.js:5`, `playit2/catalog.js:72–77`: harmadik féltől jövő képek (simpleicons, wikimedia) és egy külső audio-proxy. Ha ezek nem érhetők el, ikon- vagy funkcióhiány lesz. Nincs ellenőrizve.
5. A beosztás külső CDN-ekre támaszkodik (`index.html:10–11`, xlsx 0.18.5 és qrcodejs 1.0.0, SRI-hash nélkül).
6. `maeste/AUDIT-2026-11-22.md`: a MaEste saját auditja szerint nincs E2E teszt és CI, a backend nincs auditálva, a CSS 8000 soros.

## Utolsó QA-ítélet

2026-12-08 – **Élesíthető** (a PROJEKT.md-PR, csak dokumentáció). Az app állapota: kritikus nincs; fontos – 401 után elvész a nem mentett módosítás (index.html:335, 362), belépéskor a Tab a háttér gombjaira ugrik. Részletek: a PR #1 QA-kommentje.

## Mentett adatok formátuma

Ha a változás ezek közül bármelyik kulcsot vagy szerkezetet módosítja, automatikus merge nem lehetséges (ebben a repóban egyébként sincs automatikus merge).

### Beosztás (`/index.html`)

| Tároló | Kulcs | Tartalom |
| --- | --- | --- |
| localStorage **vagy** sessionStorage (a „Megjegyzés” opciótól függ) | `bz_token` | GitHub hozzáférési kulcs (szöveg) |
| localStorage vagy sessionStorage | `bz_repo` | adat-repó neve, alapértelmezés: `jtdevzero/beosztas-adat` |
| `window.name` (egyszeri átadás) | `bz:<kulcs>`, `bzshare:<kulcs>` | kulcsátadás fülek között |
| **JSON-adatfájl** (privát repó) | `beosztas-adat/data.json` | `{version:1, config:{defaultHours, holidays[], workSaturdays[]}, employees[], shifts[], months:{"ÉÉÉÉ-HH":{cells:{<dolgozóId>:{<nap>:<kód>}}, manualKeret:{<dolgozóId>:<óra>}}}}` (`index.html:336–337`) |

### MaEste (`maeste/`, és az ezt betöltő `maeste-test/`, `playit2/`, `playit-tv/`)

- localStorage (JSON): `maeste.filters`, `maeste.likes`, `maeste.seen`, `maeste.dismissed`, `maeste.profile`, `maeste.name`, `maeste.room`, `maeste.taste`
- sessionStorage: `maeste.access`, valamint döntés-felugró jelzők (`decisionPromptKey` alapján)
- Mentési/visszatöltési fájlformátum: `maeste/backup.js` (legfeljebb 1000 elem, legfeljebb 1 MB, `media_type`: `movie`/`tv`)

### `b/`

- Ugyanazok a kulcsok `maeste.b.` előtaggal (`b/app.js:7`): `maeste.b.filters`, `maeste.b.likes` stb.; sessionStorage: `maeste.b.access`

### PLAYIT 2 (`playit2/`)

- localStorage: `playit2.audio-results.v1` (hangsáv-ellenőrzés, 24 órás, legfeljebb 120 elem), `playit2.dub-review.v1` (szinkron-értékelések), `playit2.cinema.personal.v1` (személyes profil és kedvencek)
- sessionStorage: `playit2.catalog.comparison.v1` (6 órás cache)
- Service worker cache: `playit2-shell-v20`

Minden fenti tárolóhozzáférés try/catch-ben van.

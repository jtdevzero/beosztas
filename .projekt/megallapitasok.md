# Megállapítások – beosztas

- A repó neve és a README a beosztás-nyilvántartóról szól, de a commitok döntő része (2026-11-22 és 2026-11-26 között kb. 250 commit) a MaEste/PLAYIT filmválasztót érinti. A beosztás utoljára 2026-11-11-én változott.
- A repóban eddig nem volt PR. Minden közvetlenül a main ágra ment, és sok commit üzenete kétszer-háromszor ismétlődik.
- A beosztás adatai a privát `beosztas-adat` repóban vannak (`data.json`, GitHub Contents API-n át). Ahhoz az ügynök nem nyúl.
- A beosztás a GitHub API-t közvetlenül a böngészőből hívja a felhasználó saját fine-grained kulcsával. Az ütközéskezelés 409/422 esetén újratölt, és újrajátssza a sorban álló műveleteket (`index.html:352–368`).
- A `maeste/app.js` és a `b/app.js` majdnem azonos (1241 és 1242 sor). A `b/` csak a tároló-kulcs előtagjában tér el.
- A `playit2/` és a `playit-tv/` relatív útvonalon tölti be a `../maeste/app.js`-t és a `../maeste/styles.css`-t. Ha a `maeste/` változik, mind a négy felület érintett, ezért a QA-nak mindet néznie kell.
- A MaEste/PLAYIT külső backendet használ (`maeste-api-origin` meta), ez innen nem auditálható.
- `playit-tv/sw.js` halott fájl: sehol nincs regisztrálva.
- Döntés (2026-12-08): a kiadási definíció a README alapján a beosztásra készült, a PLAYIT-re feltételes blokkal. JT dönt a fő termékről.

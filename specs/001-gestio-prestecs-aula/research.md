# Research: Gestió de Préstecs d'Equipament d'Aula

**Date**: 2026-12-11  
**Branch**: `001-gestio-prestecs-aula`

Totes les decisions resolen punts del Technical Context sense deixar `NEEDS CLARIFICATION`.

## 1. Estructura de fitxers (imposada per requisit d'usuari + constitució)

- **Decision**: Estructura exacta a l'arrel: `index.html`, `css/styles.css`, `js/storage.js`, `js/app.js`.
- **Rationale**: Compliment directe del requisit de l'usuari i del Principi III (separació estricta HTML/CSS/JS). Manté abast mínim (Principi V).
- **Alternatives considered**: Separar en més mòduls (`ui.js`, `validators.js`) — rebutjat per sobreenginyeria en un abast de 4 fluxos; `storage.js` ja encapsula dades/validació i `app.js` la UI.

## 2. Persistència i format a localStorage

- **Decision**: Una sola clau `gestor-prestecs-aula-v2` amb un objecte JSON versionat: `{ version: 1, equips: [], prestecs: [] }`.
- **Rationale**: Una clau redueix risc d'inconsistència entre claus i permet persistència atòmica per operació (escriure tot l'estat en una sola escriptura). El camp `version` permet migracions futures sense trencar dades. Compleix Principi II.
- **Alternatives considered**: Dues claus (`equips`, `prestecs`) — rebutjat perquè una escriptura parcial podria deixar estats inconsistents; una clau separada per equip — rebutjat per complexitat innecessària.

## 3. Identitat i normalització de codi d'equip

- **Decision**: `codi` es desa `trim()`-at i es mostra tal com s'introdueix (preservant format visible), però la unicitat es comprova amb una clau normalitzada `codiNormalitzat = codi.trim().toUpperCase()`. No es permet codi buit.
- **Rationale**: Evita duplicats efectius (`port-01`, ` PORT-01 `, `Port-01`) tal com demana l'spec/assumptions, mantenint una UX tolerant. La normalització es fa a `storage.js`.
- **Alternatives considered**: Forçar majúscules en desar — viable, però es perd el format original; comparació estricta sense normalitzar — rebutjada perquè permet duplicats confusos.

## 4. Model d'estat i consistència de préstecs

- **Decision**: L'estat "Prestat"/"Disponible" de l'equip es deriva de la regla de negoci però es guarda explícitament a l'equip per a lectura ràpida; la font de veritat del préstec actiu és un registre a `prestecs` amb `dataDevolucio: null`. Cada operació que modifica estat (registrar/retornar/eliminar) valida i després persisteix l'estat complet en una sola escriptura.
- **Rationale**: Estat explícit simplifica el renderitzat; la validació creuada (no més d'un préstec actiu per equip) evita inconsistències. Escriptura atòmica cobreix FR-015.
- **Alternatives considered**: Derivar estat només dels préstecs — correcte però obliga a recalcular sempre i complica filtres; dues escriptures separades — rebutjat per risc d'inconsistència.

## 5. Identificadors de préstec

- **Decision**: Cada préstec rep un `id` únic generat amb `crypto.randomUUID()`; fallback a `Date.now().toString(36) + '-' + Math.random().toString(36).slice(2,8)` si no està disponible.
- **Rationale**: Identificador estable per retornar/eliminar del registre sense dependre de l'índex de l'array. API nativa.
- **Alternatives considered**: Índex d'array — fràgil davant reordenació/filtrat; timestamp sol — risc de col·lisió.

## 6. Dates/hora

- **Decision**: Les dates es capturen amb inputs `datetime-local` i es desen com a string en format local `YYYY-MM-DDTHH:MM` (valor natiu de l'input). Es valida que siguin dates vàlides i que `dataDevolucio >= dataSortida`.
- **Rationale**: Format natiu del formulari, sense conversió complexa ni llibreries. Comparable lexicogràficament en el mateix format. Adequat per a abast d'un sol dispositiu.
- **Alternatives considered**: ISO UTC amb `toISOString()` — afegeix conversió/zonas horàries innecessàries per a l'abast; timestamp numèric — menys llegible en dades exportades/manuals.

## 7. Gestió d'errors de localStorage

- **Decision**: `carregarDades()` embolcalla `JSON.parse` en try/catch; si la clau no existeix, retorna estat buit inicial. Si el JSON és corrupte o l'estructura no és vàlida, es fa còpia de seguretat de la clau corrupta (`gestor-prestecs-aula-v2__corrupt_backup`) i es reinicia a estat buit amb un error/avís retornat a la UI. `desaDades()` captura errors de quota i retorna `{ok:false}` sense mutar l'estat en memòria de forma inconsistent.
- **Rationale**: Compleix Principi II (gestionar dades buides/corruptes/inexistents) i FR-015.
- **Alternatives considered**: Fallar silenciosament — rebutjat; `alert()` des de storage — rebutjat per barrejar responsabilitats.

## 8. Interfície i accessibilitat

- **Decision**: Pàgina única amb seccions semàntiques (`header`, `main`, `section`, `form`, `table`), labels associats, `aria-live` per feedback, botons amb text clar, confirmació `confirm()` nativa per eliminar. CSS amb layout flex/grid, variables CSS, i breakpoints mòbils.
- **Rationale**: Compleix Principi IV amb recursos natius. `confirm()` natiu evita dependències i és accessible.
- **Alternatives considered**: Modal custom — possible però afegeix codi no essencial; s'usa `confirm()` per a l'eliminació i un bloc inline per a devolució (que necessita input de data).

## 9. Contracte de la capa de dades

- **Decision**: `storage.js` exposa un objecte global `StorageAPI` (IIFE/namespace) amb funcions pures de negoci + persistència. Cada mutació retorna `{ ok: true, data }` o `{ ok: false, error, fieldErrors? }`. `app.js` no toca `localStorage` directament.
- **Rationale**: API clara i testable manualment des de consola; separació de responsabilitats (Principi III).
- **Alternatives considered**: Mòduls ES (`type="module"`) — vàlid, però requereix servir per HTTP; per compatibilitat amb obertura directa de fitxer es prefereix scripts clàssics amb namespace. (Nota: ambdues opcions són acceptables; s'usa namespace per màxima simplicitat d'execució.)

## 10. Estratègia de proves

- **Decision**: Proves manuals guiades (quickstart) cobrint casos feliços, errors de validació, regles de negoci crítiques, persistència i corrupció de dades. Verificació amb DevTools (Application > localStorage) i consola.
- **Rationale**: La constitució demana verificació manual; no hi ha framework de tests i afegir-ne un violaria Principi V. Els contractes defineixen casos comprovables.
- **Alternatives considered**: Tests automatitzats amb runner extern — violaria zero dependències / abast.

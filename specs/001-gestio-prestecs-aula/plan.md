# Implementation Plan: Gestió de Préstecs d'Equipament d'Aula

**Branch**: `001-gestio-prestecs-aula` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-gestio-prestecs-aula/spec.md`

## Summary

Aplicació web d'una sola pàgina per gestionar l'inventari d'equipament d'aula i el cicle de préstec/devolució. Implementació 100% client-side amb HTML5 semàntic, CSS3 i JavaScript ES6+ modular (sense frameworks ni build). Persistència exclusiva a `localStorage` amb dues col·leccions (equips i préstecs), validació a la capa de dades i UI basada en seccions/taules amb feedback d'errors inline.

## Technical Context

**Language/Version**: HTML5, CSS3, JavaScript ES6+ (Vanilla, sense transpilació)  
**Primary Dependencies**: Cap (només APIs natives del navegador: DOM, `localStorage`, `crypto.randomUUID` amb fallback)  
**Storage**: `localStorage` del navegador (clau única `gestor-prestecs-aula-v2`, JSON)  
**Testing**: Proves manuals al navegador (Chrome/Firefox) seguint `quickstart.md`; sense framework de tests  
**Target Platform**: Navegador web modern d'escriptori i mòbil (últimes versions Chrome/Firefox/Edge)  
**Project Type**: Web estàtic (single-page, sense backend)  
**Performance Goals**: Operacions locals instantànies (<100 ms percebuts) per a volums d'aula (<500 equips, <5000 préstecs)  
**Constraints**: Offline-capable, zero dependències, sense build, persistència local única, dades consistents en cas d'error  
**Scale/Scope**: Ús per un sol responsable en un dispositiu/navegador; 1 pantalla amb seccions; ~4 fitxers de codi

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principi | Estat | Evidència |
|----------|-------|-----------|
| I. Stack Tecnològic Estricte | PASS | Només HTML5 + CSS3 + JS ES6+. Cap framework, cap build. |
| II. Persistència Local Exclusiva | PASS | Única font: `localStorage` clau `gestor-prestecs-aula-v2`. Sense backend/API. Gestió de dades buides/corruptes definida. |
| III. Qualitat i Claredat del Codi | PASS | Separació estricta: `index.html` (estructura), `css/styles.css` (estils), `js/storage.js` (dades/validació), `js/app.js` (UI/esdeveniments). Sense estils inline ni lògica de negoci al marcatge. |
| IV. UX i Validació | PASS | Formularis amb validació abans de desar, missatges d'error comprensibles, disseny responsiu i accessible (labels, focus, contrast). |
| V. Zero Dependències | PASS | Cap llibreria/CDN de tercers. Només APIs natives. |

**Post-design re-check**: PASS (cap violació introduïda a data-model ni contracts; la persistència és atòmica per operació i la UI no barreja responsabilitats).

## Project Structure

### Documentation (this feature)

```text
specs/001-gestio-prestecs-aula/
├── plan.md              # Aquest fitxer
├── research.md          # Decisions tècniques Phase 0
├── data-model.md        # Model de dades i validacions
├── quickstart.md        # Guia de proves manuals end-to-end
├── contracts/
│   └── storage-api.md   # Contracte de funcions de js/storage.js
└── tasks.md             # (Phase 2 - /speckit.tasks, no creat aquí)
```

### Source Code (repository root)

```text
index.html               # Estructura semàntica i punts de muntatge de la UI
css/
└── styles.css           # Estils, layout responsiu, estats visuals
js/
├── storage.js           # Model de dades, persistència localStorage, validació i regles de negoci
└── app.js               # Renderitzat DOM, gestió d'esdeveniments, coordinació amb storage.js
```

**Structure Decision**: Estructura web estàtica mínima de 4 fitxers (la proposada per l'usuari). `storage.js` concentra tota la lògica de dades/validació/regles de negoci (font única de veritat); `app.js` només llegeix/escriu a través del contracte de `storage.js` i gestiona DOM/esdeveniments. Sense carpetes addicionals per mantenir abast i simplicitat (Principi V).

## Design Overview

### 1. Estructura de fitxers (arrel)

```text
index.html
css/
└── styles.css
js/
├── storage.js
└── app.js
```

Responsabilitats:
- `index.html`: estructura semàntica, formularis, taules/contenidors, enllaç a CSS/JS.
- `css/styles.css`: layout, responsive, estats (`Disponible`/`Prestat`), errors, focus visible.
- `js/storage.js`: constants, estat, càrrega/desa `localStorage`, validació, regles de negoci, consultes.
- `js/app.js`: inicialització, esdeveniments, renderitzat, missatges UI; crida només `StorageAPI`.

### 2. Model de dades JSON (localStorage)

Clau: `gestor-prestecs-aula-v2`

```json
{
  "version": 1,
  "equips": [
    {
      "codi": "PORT-01",
      "codiNormalitzat": "PORT-01",
      "nom": "Portàtil Dell Latitude 3520",
      "categoria": "Portàtils",
      "estat": "Disponible",
      "dataAlta": "2026-12-11T09:30"
    }
  ],
  "prestecs": [
    {
      "id": "f6b1c8f0-6e2a-4a0a-9f3d-2f1d8e9a1234",
      "codiEquip": "PORT-01",
      "codiEquipNormalitzat": "PORT-01",
      "nomEquipSnapshot": "Portàtil Dell Latitude 3520",
      "categoriaEquipSnapshot": "Portàtils",
      "nomAlumne": "Anna Puig",
      "grupCurs": "1r DAM A",
      "dataSortida": "2026-12-11T10:15",
      "dataDevolucio": null,
      "estat": "Actiu"
    }
  ]
}
```

Tipus/regles:
- `version`: number (`1`).
- `equips[].codi/nom/categoria`: string no buit (trim). `codiNormalitzat = codi.trim().toUpperCase()` (únic).
- `equips[].estat`: `"Disponible" | "Prestat"`. `dataAlta`: string `YYYY-MM-DDTHH:MM`.
- `prestecs[].id`: string únic. `estat`: `"Actiu" | "Retornat"`.
- `prestecs[].dataSortida/dataDevolucio`: string `YYYY-MM-DDTHH:MM`; `dataDevolucio` és `null` si actiu, i `>= dataSortida` si retornat.
- Snapshots (`nomEquipSnapshot`, `categoriaEquipSnapshot`) preserven historial.

### 3. Contracte de funcions (`js/storage.js`)

Totes les mutacions retornen `Result`: `{ ok:true, data }` o `{ ok:false, error, fieldErrors? }`. Validar abans de persistir; persistència atòmica amb rollback en error.

| Funció | Signatura | Responsabilitat / Validació |
|--------|-----------|-----------------------------|
| `carregarDades()` | `() -> Result<AppState>` | Carrega de localStorage; si buit crea estat inicial; si corrupte fa backup i reinicia amb avís. |
| `obtenirEstat()` | `() -> AppState` | Retorna còpia de l'estat en memòria. |
| `afegirEquip(input)` | `({codi,nom,categoria}) -> Result<Equip>` | Valida camps, unicitat de codi normalitzat; crea equip `Disponible`. |
| `llistarEquips(filtres?)` | `({estat,categoria,text}?) -> Equip[]` | Filtra per estat/categoria/text (codi+nom). |
| `eliminarEquip(codiEquip)` | `(string) -> Result` | Bloqueja si hi ha préstec actiu; si no, elimina equip (historial conserva snapshot). |
| `registrarPrestec(input)` | `({codiEquip,nomAlumne,grupCurs,dataSortida}) -> Result<Prestec>` | Valida camps/data; equip ha d'existir i estar `Disponible`; crea préstec actiu i marca equip `Prestat`. |
| `retornarPrestec(input)` | `({idPrestec?,codiEquip?,dataDevolucio}) -> Result<Prestec>` | Valida préstec actiu i data (>= sortida); marca retornat i equip `Disponible`. |
| `llistarPrestecsActius(filtres?)` | `({text}?) -> Prestec[]` | Només actius; cerca per equip/alumne. |
| `llistarHistorialPrestecs(filtres?)` | `({text,categoria}?) -> Prestec[]` | Només retornats; cerca per equip/alumne/categoria snapshot. |
| Helpers | `normalitzarCodi`, `esDataValida`, `araLocalInput`, `obtenirEquipPerCodi`, `obtenirPrestecActiuPerEquip` | Normalització, validació de dates, cerca interna. |

### 4. Disseny d'interfície (index.html + app.js)

Pàgina única amb seccions visibles (sense routing):

- **Capçalera**: títol "Gestor de Préstecs d'Equipament d'Aula" i comptadors ràpids (total, disponibles, prestats).
- **Missatges de feedback**: àrea `aria-live="polite"` per a èxits/errors globals.
- **Secció Inventari / Alta d'equip**:
  - Formulari: `codi` (text, obligatori), `nom/descripció` (text, obligatori), `categoria` (text amb suggeriments `datalist`: Portàtils, Cables HDMI, Plaques Arduino, Adaptadors; obligatori), botó "Afegir equip".
  - Filtres: estat (Tots/Disponible/Prestat), categoria (Totes + categories presents), cerca per text (codi/nom).
  - Taula d'equips: columnes Codi, Nom/Descripció, Categoria, Estat, Acció. Accions per fila: "Prestar" (només si Disponible), "Eliminar" (només si Disponible; amb confirmació).
- **Secció Registrar préstec** (panell/formulari contextual):
  - S'obre en prémer "Prestar" sobre un equip disponible (mostra equip seleccionat en lectura).
  - Camps: `nom alumne` (obligatori), `grup/curs` (obligatori), `data/hora sortida` (`datetime-local`, obligatori; per defecte ara).
  - Botons: "Confirmar préstec", "Cancel·lar".
- **Secció Préstecs actius**:
  - Taula: Equip (codi+nom), Alumne, Grup/Curs, Data/hora sortida, Acció "Retornar".
  - En prémer "Retornar": control inline per `data/hora devolució` (`datetime-local`, per defecte ara) amb Confirmar/Cancel·lar.
- **Secció Historial de préstecs retornats**:
  - Taula: Equip, Alumne, Grup/Curs, Sortida, Devolució.
  - Filtre per text (equip/alumne).

Comportament UI:
- Tota acció d'escriptura passa per `storage.js`; la UI només pinta el resultat/error retornat.
- Després d'operació correcta: refresc de llistes/comptadors, neteja formulari afectat, missatge d'èxit.
- Errors de validació: missatge per camp + resum a `aria-live`; no es persisteix res.
- Confirmació abans d'eliminar. Taules amb scroll horitzontal en mòbil; focus visible i labels associats.

### 5. Flux de dades i atomicitat

1. `app.js` inicialitza: `StorageAPI.carregarDades()` i `render()`.
2. Usuari envia formulari / clica acció → `app.js` recull dades → crida funció de `StorageAPI`.
3. `storage.js` valida, aplica regla de negoci, muta còpia/estat, persisteix atòmicament (`desaDades()`), retorna `Result`.
4. Si falla la persistència: rollback en memòria i `ok:false`.
5. `app.js` mostra feedback i re-renderitza.

### 6. Estratègia de proves manuals

Detall executable a [quickstart.md](./quickstart.md). Cobertura mínima:
- Alta vàlida + rebuig de codi duplicat (incloent majúscules/espais).
- Préstec d'equip disponible + bloqueig si ja prestat.
- Devolució vàlida + rebuig de data devolució anterior a sortida.
- Eliminació bloquejada amb préstec actiu; eliminació permesa sense préstec actiu.
- Filtres d'inventari i historial.
- Persistència després de recarregar.
- Recuperació davant `localStorage` corrupte (reset controlat a estat buit + avís).
- Responsivitat (ample mòbil) i navegació per teclat/focus.

## Complexity Tracking

> Cap violació de constitució. Sense justificacions pendents.

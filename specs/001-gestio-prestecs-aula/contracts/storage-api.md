# Contracte de la Capa de Dades: `js/storage.js`

**Mòdul**: `StorageAPI` (namespace global, IIFE).  
**Responsabilitat**: persistència a `localStorage`, validació, regles de negoci i consultes.  
**Consumidor**: `js/app.js` (DOM/esdeveniments). `app.js` NO accedeix a `localStorage` directament.

## Constants

```js
const STORAGE_KEY = "gestor-prestecs-aula-v2";
const SCHEMA_VERSION = 1;
```

## Tipus (forma lògica)

```text
Result<T> = { ok: true, data: T, message?: string }
          | { ok: false, error: string, fieldErrors?: { [camp: string]: string } }

EstatEquip = "Disponible" | "Prestat"
EstatPrestec = "Actiu" | "Retornat"
```

## Funcions públiques

### 1. `carregarDades() -> Result<AppState>`

- **Propòsit**: carregar estat des de `localStorage` a l'inici.
- **Comportament**:
  - Si no existeix la clau: retorna estat inicial `{version:1,equips:[],prestecs:[]}`.
  - Si existeix i és vàlid: retorna estat parsejat.
  - Si JSON és corrupte o estructura invàlida: copia valor corrupte a `gestor-prestecs-aula-v2__corrupt_backup`, reinicia a estat inicial, retorna `{ ok:false, error:"Dades corruptes. S'ha reiniciat l'estat.", data: <estatInicial> }` (o equivalent que permeti a la UI avisar i continuar).
- **Errors**: corrupció/estructura invàlida.

### 2. `obtenirEstat() -> AppState`

- **Propòsit**: obtenir còpia de l'estat en memòria (per renderitzar).
- **Comportament**: retorna còpia defensiva (no referència mutable interna).

### 3. `desaDades() -> Result<null>` (interna, però documentada)

- **Propòsit**: persistir l'estat complet actual a `localStorage`.
- **Comportament**: serialitza `AppState`; en error de quota/accés retorna `{ok:false,error}` i NO deixa estat parcial persistit.
- **Nota**: cridada només per mutacions després de validar.

### 4. `afegirEquip(input) -> Result<Equip>`

- **Input**:
  ```js
  { codi: string, nom: string, categoria: string }
  ```
- **Validacions**:
  - `codi` trim no buit; `codiNormalitzat` no duplicat (case-insensitive, trim).
  - `nom` trim no buit.
  - `categoria` trim no buida.
- **Efecte**: crea equip amb `estat:"Disponible"`, `dataAlta` actual, `codiNormalitzat`.
- **Errors/fieldErrors**:
  - `codi`: "El codi és obligatori." / "Ja existeix un equip amb aquest codi."
  - `nom`: "El nom/descripció és obligatori."
  - `categoria`: "La categoria és obligatòria."

### 5. `llistarEquips(filtres?) -> Equip[]`

- **Input opcional**:
  ```js
  { estat?: "Tots"|"Disponible"|"Prestat", categoria?: string|"Totes", text?: string }
  ```
- **Comportament**: retorna equips que compleixen tots els filtres. `text` cerca case-insensitive sobre `codi` i `nom`. Ordenació per defecte: `dataAlta` desc o `codi` asc (consistent).

### 6. `eliminarEquip(codiEquip) -> Result<{ codi: string }>`

- **Input**: `codiEquip: string` (codi visible o normalitzat).
- **Validacions**:
  - L'equip ha d'existir.
  - No pot tenir cap préstec amb `estat:"Actiu"` (FR-010).
- **Efecte**: elimina l'equip de `equips`. Els préstecs retornats associats es conserven (historial) amb snapshot.
- **Errors**:
  - "No s'ha trobat l'equip."
  - "No es pot eliminar un equip amb un préstec actiu. Retorna'l abans."

### 7. `registrarPrestec(input) -> Result<Prestec>`

- **Input**:
  ```js
  { codiEquip: string, nomAlumne: string, grupCurs: string, dataSortida: string }
  ```
- **Validacions**:
  - Equip existeix.
  - Equip estat `"Disponible"` i no hi ha préstec actiu existent (FR-006).
  - `nomAlumne` trim no buit.
  - `grupCurs` trim no buit.
  - `dataSortida` present i format `YYYY-MM-DDTHH:MM` vàlid.
- **Efecte atòmic**:
  - crea préstec `{id, codiEquip, codiEquipNormalitzat, nomEquipSnapshot, categoriaEquipSnapshot, nomAlumne, grupCurs, dataSortida, dataDevolucio:null, estat:"Actiu"}`.
  - marca equip com `"Prestat"`.
  - persisteix.
- **Errors/fieldErrors**:
  - `codiEquip`: "L'equip no existeix." / "L'equip ja està prestat."
  - `nomAlumne`: "El nom de l'alumne és obligatori."
  - `grupCurs`: "El grup/curs és obligatori."
  - `dataSortida`: "La data/hora de sortida és obligatòria." / "La data/hora de sortida no és vàlida."

### 8. `retornarPrestec(input) -> Result<Prestec>`

- **Input**:
  ```js
  { idPrestec?: string, codiEquip?: string, dataDevolucio: string }
  ```
  (s'accepta `idPrestec` preferent; alternativament `codiEquip` per trobar el préstec actiu)
- **Validacions**:
  - Existeix un préstec actiu corresponent.
  - `dataDevolucio` present i vàlida.
  - `dataDevolucio >= dataSortida`.
- **Efecte atòmic**:
  - actualitza préstec: `estat:"Retornat"`, `dataDevolucio`.
  - marca equip com `"Disponible"`.
  - persisteix.
- **Errors/fieldErrors**:
  - `prestec`: "No hi ha cap préstec actiu per aquest equip."
  - `dataDevolucio`: "La data/hora de devolució és obligatòria." / "La data/hora de devolució no és vàlida." / "La devolució no pot ser anterior a la sortida."

### 9. `llistarPrestecsActius(filtres?) -> Prestec[]`

- **Input opcional**: `{ text?: string }` (cerca per codi/nom equip o nom alumne/grup).
- **Comportament**: retorna préstecs amb `estat:"Actiu"`, enriquits opcionalment amb dades d'equip actual (per render). Ordenació: `dataSortida` desc.

### 10. `llistarHistorialPrestecs(filtres?) -> Prestec[]`

- **Input opcional**: `{ text?: string, categoria?: string }`.
- **Comportament**: retorna préstecs amb `estat:"Retornat"`. `text` cerca sobre equip/alumne. `categoria` usa snapshot. Ordenació: `dataDevolucio` desc.

### 11. Helpers (poden ser interns, però contracte útil)

- `normalitzarCodi(codi) -> string`
- `esDataValida(valor) -> boolean` (validació `YYYY-MM-DDTHH:MM`)
- `araLocalInput() -> string` (valor per defecte `datetime-local`)
- `obtenirEquipPerCodi(codi) -> Equip | null`
- `obtenirPrestecActiuPerEquip(codiEquip) -> Prestec | null`

## Contracte d'errors i atomicitat

- Cap mutació escriu a `localStorage` abans de passar totes les validacions.
- L'ordre de mutació és: validar -> clonar/mutar estat en memòria -> `desaDades()` -> confirmar resultat. Si `desaDades()` falla, es restaura l'estat previ en memòria (rollback) i es retorna error.
- La UI mai no assumeix èxit; sempre comprova `result.ok`.

## Exemples d'ús

```js
const r1 = StorageAPI.afegirEquip({ codi: "PORT-01", nom: "Dell Latitude", categoria: "Portàtils" });
// { ok: true, data: { ...estat:"Disponible"... } }

const r2 = StorageAPI.registrarPrestec({
  codiEquip: "PORT-01",
  nomAlumne: "Anna Puig",
  grupCurs: "1r DAM A",
  dataSortida: "2026-12-11T10:15"
});
// { ok: true, data: { id:"...", estat:"Actiu", ... } }

const r3 = StorageAPI.retornarPrestec({ idPrestec: r2.data.id, dataDevolucio: "2026-12-11T12:00" });
// { ok: true, data: { ...estat:"Retornat"... } }
```

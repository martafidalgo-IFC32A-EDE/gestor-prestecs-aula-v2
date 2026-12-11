# Data Model: Gestió de Préstecs d'Equipament d'Aula

**Date**: 2026-12-11  
**Source**: [spec.md](./spec.md) / [research.md](./research.md)

## Emmagatzematge

- **Clau localStorage**: `gestor-prestecs-aula-v2`
- **Format**: JSON string d'un objecte `AppState`.
- **Esquema**: versionat (`version: 1`) per suportar migracions.

## Entitats

### AppState (arrel)

| Camp | Tipus | Obligatori | Descripció |
|------|------|------------|------------|
| `version` | number (enter) | Sí | Versió d'esquema. Valor actual: `1`. |
| `equips` | `Equip[]` | Sí | Llista d'equips registrats. |
| `prestecs` | `Prestec[]` | Sí | Llista de préstecs (actius i retornats). |

Estat inicial (buit):

```json
{
  "version": 1,
  "equips": [],
  "prestecs": []
}
```

### Equip

| Camp | Tipus | Obligatori | Restriccions / Regles |
|------|------|------------|-----------------------|
| `codi` | string | Sí | Identificador únic visible. `trim()` obligatori; no buit. Unicitat case-insensitive + trim (veure `codiNormalitzat`). Es recomana format tipus `PORT-01`. |
| `codiNormalitzat` | string | Sí | `codi.trim().toUpperCase()`. Clau interna per comprovar duplicats. No exposar com a camp editable. |
| `nom` | string | Sí | Nom/descripció de l'equip. `trim()` obligatori; no buit. Màx. recomanat 100 caràcters. |
| `categoria` | string | Sí | Categoria (p. ex. Portàtils, Cables HDMI, Plaques Arduino, Adaptadors). `trim()` obligatori; no buit. |
| `estat` | string enum | Sí | `"Disponible"` o `"Prestat"`. Inicial: `"Disponible"`. |
| `dataAlta` | string | Sí | Data/hora ISO local de creació (`YYYY-MM-DDTHH:MM`). Informativa. |

Exemple:

```json
{
  "codi": "PORT-01",
  "codiNormalitzat": "PORT-01",
  "nom": "Portàtil Dell Latitude 3520",
  "categoria": "Portàtils",
  "estat": "Disponible",
  "dataAlta": "2026-12-11T09:30"
}
```

### Prestec

| Camp | Tipus | Obligatori | Restriccions / Regles |
|------|------|------------|-----------------------|
| `id` | string | Sí | Identificador únic del préstec (UUID o fallback). Immutable. |
| `codiEquip` | string | Sí | Referència al `codi` de l'equip. Ha existir a `equips`. |
| `codiEquipNormalitzat` | string | Sí | Normalitzat per cercar l'equip. |
| `nomAlumne` | string | Sí | Nom de l'alumne. `trim()`; no buit. |
| `grupCurs` | string | Sí | Grup/curs (p. ex. `1r DAM A`). `trim()`; no buit. |
| `dataSortida` | string | Sí | `YYYY-MM-DDTHH:MM` (datetime-local). Vàlida. |
| `dataDevolucio` | string \| null | Sí | `null` mentre actiu. `YYYY-MM-DDTHH:MM` en retornar. Ha de ser >= `dataSortida`. |
| `estat` | string enum | Sí | `"Actiu"` o `"Retornat"`. |

Exemple (actiu):

```json
{
  "id": "f6b1c8f0-6e2a-4a0a-9f3d-2f1d8e9a1234",
  "codiEquip": "PORT-01",
  "codiEquipNormalitzat": "PORT-01",
  "nomAlumne": "Anna Puig",
  "grupCurs": "1r DAM A",
  "dataSortida": "2026-12-11T10:15",
  "dataDevolucio": null,
  "estat": "Actiu"
}
```

Exemple (retornat): igual amb `dataDevolucio: "2026-12-11T12:00"` i `estat: "Retornat"`.

## Relacions

- Un `Equip` té 0..N `Prestec`.
- Un `Equip` pot tenir com a màxim **1** `Prestec` amb `estat === "Actiu"` alhora.
- Un `Prestec` pertany a exactament 1 `Equip` (per `codiEquipNormalitzat`).

## Regles de validació

### Equip (alta)
- `codi`: obligatori, `trim()` no buit. Rebutjar si existeix cap equip amb mateix `codiNormalitzat` (FR-001, FR-002).
- `nom`: obligatori, `trim()` no buit.
- `categoria`: obligatòria, `trim()` no buida.
- En crear: `estat = "Disponible"`, `dataAlta = ara`, `codiNormalitzat` calculat.

### Préstec (registrar)
- Equip ha d'existir (per codi/codiNormalitzat).
- Equip ha d'estar `Disponible` (FR-006). Comprovació defensiva: no hi ha cap altre préstec `Actiu` per al mateix equip.
- `nomAlumne`, `grupCurs`, `dataSortida`: obligatoris, no buits.
- `dataSortida`: format datetime-local vàlid.
- En crear: `id` únic, `dataDevolucio = null`, `estat = "Actiu"`, equip passa a `"Prestat"` (FR-007).

### Devolució
- Préstec ha d'existir i estar `Actiu`.
- `dataDevolucio`: obligatòria, format vàlid.
- `dataDevolucio >= dataSortida` (comparació de strings `YYYY-MM-DDTHH:MM` o timestamps equivalents).
- En retornar: préstec `estat = "Retornat"`, `dataDevolucio` assignada, equip passa a `"Disponible"` (FR-008/FR-009).

### Eliminació d'equip
- Equip ha d'existir.
- No pot tenir cap préstec `Actiu` (FR-010).
- En eliminar: s'elimina l'equip; els préstecs retornats associats es conserven a l'historial (decisió: conservar traçabilitat) O s'eliminen en cascada. **Decisió**: es conserven els préstecs retornats però la UI mostra "Equip eliminat (codi)" si no es troba; per simplicitat d'implementació inicial es permet eliminar només equips sense cap préstec (actiu ni retornat) o, alternativament, es bloqueja si té préstec actiu i es demana confirmació si té historial. **Decisió final (simple i segura)**: bloquejar eliminació si té préstec actiu; si només té historial retornat, permetre eliminació amb confirmació i conservar l'historial (el préstec manté el codi/nom snapshot). Per això el préstec desa `nomEquipSnapshot` i `categoriaEquipSnapshot`.

### Ajust de model (afegit per traçabilitat d'historial)

| Camp addicional a Prestec | Tipus | Obligatori | Descripció |
|---------------------------|-------|------------|------------|
| `nomEquipSnapshot` | string | Sí | Nom de l'equip en el moment del préstec. |
| `categoriaEquipSnapshot` | string | Sí | Categoria en el moment del préstec. |

Això garanteix que l'historial resta llegible encara que l'equip es modifiqui/eliminés en el futur.

## Transicions d'estat

### Equip
```text
(inexistent) --afegirEquip vàlid--> Disponible
Disponible   --registrarPrestec vàlid--> Prestat
Prestat      --retornarPrestec vàlid--> Disponible
Disponible   --eliminarEquip (sense préstec actiu)--> (inexistent)
Prestat      --eliminarEquip--> BLOQUEJAT (error)
```

### Prestec
```text
(inexistent) --registrarPrestec vàlid--> Actiu
Actiu        --retornarPrestec vàlid--> Retornat
Retornat     --(cap transició)--> Retornat
```

## Invariants

- `equips[].codiNormalitzat` és únic dins de `equips`.
- Com a màxim 1 préstec `Actiu` per `codiEquipNormalitzat`.
- Si un préstec és `Actiu`, el seu equip és `Prestat`; si no hi ha préstec actiu, l'equip és `Disponible`.
- `dataDevolucio` és `null` sii `estat` és `Actiu`.
- Cap operació persisteix estat parcial: es valida tot i després s'escriu l'`AppState` complet.

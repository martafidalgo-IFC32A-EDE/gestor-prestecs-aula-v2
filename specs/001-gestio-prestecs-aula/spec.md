# Feature Specification: Gestió de Préstecs d'Equipament d'Aula

**Feature Branch**: `[001-gestio-prestecs-aula]`  
**Created**: 2026-12-11  
**Status**: Draft  
**Input**: User description: "Crea l'especificació funcional per a una aplicació de Gestió de Préstecs d'Equipament d'Aula (portàtils, cables HDMI, plaques Arduino, adaptadors). Funcionalitats principals: Gestió d'inventari: donar d'alta nous equips amb un codi identificador únic (ex. PORT-01), nom/descripció i categoria. Cada equip pot estar en estat \"Disponible\" o \"Prestat\". Registre de préstecs: prestar un equip disponible a un alumne (nom de l'alumne, grup/curs, data i hora de sortida). En fer el préstec, l'equip passa automàticament a \"Prestat\". Devolució d'equips: marcar un préstec actiu com a retornat (registrant la data i hora de devolució), alliberant l'equip perquè torni a estar \"Disponible\". Consulta i filtratge: veure d'un cop d'ull quins equips estan disponibles, quins estan prestats (i qui els té) i consultar l'historial de préstecs retornats. Regles de negoci crítiques: No es pot registrar un equip amb un codi identificador duplicat. No es pot prestar un equip que ja es troba en estat \"Prestat\". No es pot eliminar de l'inventari un equip que tingui un préstec actiu sense retornar."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Alta i consulta d'equipament d'inventari (Priority: P1)

Com a responsable de l'aula, vull donar d'alta equips amb un codi únic, nom/descripció i categoria, i veure'n l'estat, per saber quin material hi ha i si està disponible.

**Why this priority**: Sense inventari registrat no es pot fer cap préstec ni seguiment; és la base del sistema.

**Independent Test**: Es pot provar creant diversos equips i verificant que apareixen al llistat amb el seu estat inicial "Disponible", sense necessitat de fer cap préstec.

**Acceptance Scenarios**:

1. **Given** l'inventari està buit o conté equips existents, **When** el responsable introdueix un codi únic (p. ex. PORT-01), nom/descripció i categoria i confirma l'alta, **Then** l'equip queda registrat amb estat "Disponible" i és visible al llistat.
2. **Given** ja existeix un equip amb codi "PORT-01", **When** el responsable intenta donar d'alta un altre equip amb el mateix codi, **Then** el sistema rebutja l'alta i mostra un missatge clar indicant que el codi ja existeix, sense crear cap registre duplicat.
3. **Given** existeixen equips registrats, **When** el responsable consulta l'inventari, **Then** veu per a cada equip el codi, nom/descripció, categoria i estat actual.

---

### User Story 2 - Registre de préstec d'un equip (Priority: P1)

Com a responsable de l'aula, vull registrar el préstec d'un equip disponible a un alumne indicant-ne les dades i el moment de sortida, per tenir control de qui té cada material.

**Why this priority**: És l'objectiu principal de l'aplicació: controlar la sortida d'equipament i evitar pèrdues.

**Independent Test**: Es pot provar amb un equip prèviament registrat com a "Disponible", registrant un préstec i verificant que l'equip passa a "Prestat" i que el préstec mostra l'alumne i la data/hora de sortida.

**Acceptance Scenarios**:

1. **Given** un equip en estat "Disponible", **When** el responsable registra un préstec indicant nom de l'alumne, grup/curs i data/hora de sortida, **Then** es crea el registre de préstec actiu i l'equip passa automàticament a estat "Prestat".
2. **Given** un equip en estat "Prestat", **When** el responsable intenta registrar un nou préstec sobre el mateix equip, **Then** el sistema impedeix l'operació i informa que l'equip ja està prestat.
3. **Given** el formulari de préstec, **When** falta una dada obligatòria (nom alumne, grup/curs o data/hora de sortida) o és invàlida, **Then** el sistema no registra el préstec i indica quin camp cal corregir.

---

### User Story 3 - Devolució d'un equip prestat (Priority: P2)

Com a responsable de l'aula, vull marcar un préstec actiu com a retornat registrant la data i hora de devolució, per alliberar l'equip i deixar constància del retorn.

**Why this priority**: Tanca el cicle del préstec i permet reutilitzar l'equip; sense devolució el control d'inventari queda bloquejat.

**Independent Test**: Es pot provar amb un equip que tingui un préstec actiu, registrant-ne la devolució i verificant que el préstec queda tancat i l'equip torna a "Disponible".

**Acceptance Scenarios**:

1. **Given** un equip amb un préstec actiu, **When** el responsable marca el préstec com a retornat i registra la data/hora de devolució, **Then** el préstec queda registrat com a retornat amb la data/hora de devolució i l'equip passa a estat "Disponible".
2. **Given** un equip que ja està "Disponible" (sense préstec actiu), **When** el responsable consulta les seves accions, **Then** no s'ofereix l'acció de retornar préstec actiu per a aquell equip.
3. **Given** un préstec actiu, **When** s'intenta registrar una devolució sense data/hora de devolució vàlida, **Then** el sistema no tanca el préstec i mostra un missatge d'error comprensible.

---

### User Story 4 - Consulta d'estat i historial de préstecs (Priority: P3)

Com a responsable de l'aula, vull veure d'un cop d'ull quins equips estan disponibles, quins estan prestats i a qui, i consultar l'historial de préstecs retornats, per fer seguiment i resoldre dubtes ràpidament.

**Why this priority**: Aporta visibilitat i traçabilitat, però el valor operatiu bàsic ja queda cobert amb alta, préstec i devolució.

**Independent Test**: Es pot provar amb dades de mostra (equips disponibles, prestats i préstecs ja retornats) verificant que els filtres/vistes mostren la informació correcta en cada cas.

**Acceptance Scenarios**:

1. **Given** existeixen equips en diferents estats, **When** el responsable consulta la vista d'estat, **Then** pot distingir clarament quins equips estan "Disponible" i quins "Prestat".
2. **Given** existeixen equips prestats, **When** el responsable consulta els equips prestats, **Then** veu per a cada un qui el té (nom alumne i grup/curs) i la data/hora de sortida.
3. **Given** existeixen préstecs ja retornats, **When** el responsable consulta l'historial, **Then** veu els préstecs retornats amb equip, alumne, data/hora de sortida i data/hora de devolució.
4. **Given** existeixen molts registres, **When** el responsable aplica un filtre (per estat, categoria o alumne/equip segons la vista), **Then** el llistat mostra només els registres que compleixen el criteri seleccionat.

---

### Edge Cases

- Què passa quan es intenta donar d'alta un equip amb camps obligatoris buits (codi, nom/descripció o categoria)? El sistema rebutja l'alta i indica els camps requerits.
- Què passa quan el codi introduït difereix només per espais o majúscules/minúscules d'un codi existent? El sistema ha de tractar el codi de manera coherent per evitar duplicats efectius (es defineix la regla exacta a Assumptions).
- Què passa quan s'intenta eliminar un equip que té un préstec actiu? El sistema ho impedeix i informa que cal retornar el préstec abans d'eliminar-lo.
- Què passa quan s'intenta eliminar un equip "Disponible" sense préstec actiu? El sistema permet l'eliminació després d'una confirmació explícita per evitar esborrats accidentals.
- Què passa quan no hi ha cap equip o cap préstec registrat? Les vistes mostren un estat buit comprensible amb indicació de com començar.
- Què passa quan la data/hora de devolució és anterior a la data/hora de sortida? El sistema rebutja la devolució i demana una data/hora vàlida.
- Què passa quan es produeix un error en desar una operació? El sistema mostra un missatge clar i no deixa l'equip en un estat inconsistent (p. ex. préstec creat però equip encara "Disponible", o a l'inrevés).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permetre donar d'alta un equip amb codi identificador únic, nom/descripció i categoria.
- **FR-002**: El sistema MUST validar que el codi identificador no estigui buit i que no existeixi ja un altre equip amb el mateix codi.
- **FR-003**: El sistema MUST assignar l'estat inicial "Disponible" a tot equip nou donat d'alta.
- **FR-004**: El sistema MUST mostrar un llistat d'equips amb, com a mínim, codi, nom/descripció, categoria i estat actual.
- **FR-005**: El sistema MUST permetre registrar un préstec d'un equip "Disponible" indicant nom de l'alumne, grup/curs i data/hora de sortida.
- **FR-006**: El sistema MUST impedir el registre d'un préstec si l'equip seleccionat ja està en estat "Prestat".
- **FR-007**: El sistema MUST canviar automàticament l'estat d'un equip a "Prestat" quan es registra un préstec vàlid sobre aquell equip.
- **FR-008**: El sistema MUST permetre marcar com a retornat un préstec actiu registrant la data/hora de devolució.
- **FR-009**: El sistema MUST canviar automàticament l'estat d'un equip a "Disponible" quan el seu préstec actiu es marca com a retornat.
- **FR-010**: El sistema MUST impedir eliminar un equip de l'inventari mentre tingui un préstec actiu sense retornar.
- **FR-011**: El sistema MUST permetre consultar quins equips estan disponibles i quins estan prestats, incloent per als prestats la identitat de l'alumne (nom i grup/curs) i la data/hora de sortida.
- **FR-012**: El sistema MUST permetre consultar l'historial de préstecs retornats amb, com a mínim, equip, alumne, data/hora de sortida i data/hora de devolució.
- **FR-013**: El sistema MUST oferir mecanismes de filtratge per localitzar ràpidament equips o préstecs (com a mínim per estat de l'equip; i per categoria o criteri equivalent quan la vista ho requereixi).
- **FR-014**: El sistema MUST validar les dades obligatòries abans de desar qualsevol alta, préstec o devolució, i mostrar missatges d'error comprensibles.
- **FR-015**: El sistema MUST impedir que una operació fallida deixi dades inconsistents (per exemple, un préstec sense canvi d'estat de l'equip o un canvi d'estat sense registre de préstec).
- **FR-016**: El sistema MUST conservar els registres d'equips i préstecs entre sessions perquè la informació no es perdi en tancar l'aplicació.

### Key Entities *(include if feature involves data)*

- **Equip**: Element físic de l'aula susceptible de préstec. Atributs clau: codi identificador únic, nom/descripció, categoria, estat actual ("Disponible" o "Prestat"). Relació: pot tenir zero o molts préstecs associats al llarg del temps, però com a màxim un préstec actiu en un moment donat.
- **Préstec**: Registre d'una cessió temporal d'un equip a un alumne. Atributs clau: equip associat, nom de l'alumne, grup/curs, data/hora de sortida, data/hora de devolució (buida mentre estigui actiu), estat (actiu o retornat). Relació: pertany a un únic equip.
- **Alumne (dada del préstec)**: Persona que rep l'equip. En aquest abast es registra com a informació del préstec (nom i grup/curs), sense necessitat de gestió d'un catàleg d'alumnes independent.

## Assumptions

- L'aplicació l'utilitza un responsable/professor d'aula; no es contempla autenticació ni rols diferenciats en aquesta versió.
- El codi d'equip és únic sense distingir majúscules/minúscules i ignorant espais sobrants als extrems; es mostra tal com el responsable l'introdueix o normalitzat de forma consistent.
- Les categories són valors lliures o una llista simple definida per l'ús (p. ex. Portàtils, Cables, Arduino, Adaptadors); no cal un manteniment avançat de categories.
- La data/hora de sortida i de devolució es poden introduir manualment o proposar-se amb el moment actual, però sempre han de ser valors vàlids.
- Un equip només pot tenir un préstec actiu alhora; l'historial de préstecs retornats es conserva.
- "Eliminar equip" es considera una operació secundària; si s'ofereix, ha de respectar la regla de no eliminar equips amb préstec actiu.
- L'àmbit és d'un sol dispositiu/navegador d'aula; no es requereix sincronització multiusuari ni multi-dispositiu en temps real.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un responsable pot donar d'alta un equip vàlid en menys de 30 segons.
- **SC-002**: Un responsable pot registrar un préstec d'un equip disponible en menys de 30 segons.
- **SC-003**: Un responsable pot registrar la devolució d'un préstec actiu en menys de 20 segons.
- **SC-004**: El 100% dels intents de crear un codi d'equip duplicat són rebutjats amb un missatge clar i sense crear duplicats.
- **SC-005**: El 100% dels intents de prestar un equip ja prestat són bloquejats sense alterar l'estat existent.
- **SC-006**: El 100% dels intents d'eliminar un equip amb préstec actiu són bloquejats.
- **SC-007**: En qualsevol moment, un responsable pot identificar en menys de 10 segons si un equip concret està disponible o qui el té prestat.
- **SC-008**: El 95% dels responsables d'aula completa el flux principal (alta d'equip, préstec i devolució) al primer intent sense ajuda externa.
- **SC-009**: Les dades d'inventari i préstecs registrades romanen disponibles després de tancar i tornar a obrir l'aplicació en el mateix entorn d'ús.

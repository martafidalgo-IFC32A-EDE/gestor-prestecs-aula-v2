<!--
Sync Impact Report
- Version change: (template, no prior version) -> 1.0.0
- Modified principles:
  - [PRINCIPLE_1_NAME] -> I. Stack Tecnològic Estricte (NON-NEGOTIABLE)
  - [PRINCIPLE_2_NAME] -> II. Persistència Local Exclusiva
  - [PRINCIPLE_3_NAME] -> III. Qualitat i Claredat del Codi
  - [PRINCIPLE_4_NAME] -> IV. Experiència d'Usuari i Validació
  - [PRINCIPLE_5_NAME] -> V. Restricció d'Abast i Zero Dependències
- Added sections:
  - Restriccions d'Arquitectura
  - Flux de Qualitat i Validació
- Removed sections:
  - Cap (seccions de plantilla substituïdes)
- Templates requiring updates:
  - ✅ .specify/memory/constitution.md (actualitzada)
  - ⚠ .specify/templates/plan-template.md (pendent de revisió en ús futur)
  - ⚠ .specify/templates/spec-template.md (pendent de revisió en ús futur)
  - ⚠ .specify/templates/tasks-template.md (pendent de revisió en ús futur)
- Follow-up TODOs: Cap
-->
# Gestor Préstecs Aula v2 Constitution

## Core Principles

### I. Stack Tecnològic Estricte (NON-NEGOTIABLE)
Tot el projecte s'ha d'implementar exclusivament amb HTML5 semàntic, CSS3
modern i JavaScript Vanilla (ES6+). No es permeten frameworks ni llibreries
externes per a la capa d'interfície o lògica. El codi ha de funcionar
directament al navegador sense passos de compilació obligatoris ni
dependències de runtime de tercers.

### II. Persistència Local Exclusiva
Totes les dades del sistema es desen i es llegeixen únicament des de
`localStorage` del navegador. El projecte no ha d'incloure backend, APIs
externes per a persistència ni bases de dades remotes. Qualsevol funcionalitat
que impliqui emmagatzematge ha de definir una clau/estructura clara a
`localStorage` i gestionar els casos de dades buides, corruptes o inexistents.

### III. Qualitat i Claredat del Codi
El codi ha de ser modular i llegible. Les variables, funcions i fitxers han
de tenir noms descriptius i coherents amb el seu propòsit. S'exigeix una
separació estricta de responsabilitats: estructura a HTML, estils a CSS i
lògica/dades a JavaScript. No es permet barrejar lògica de negoci dins del
marcatge ni estils en línia excepte quan no hi hagi alternativa tècnica
justificada.

### IV. Experiència d'Usuari i Validació
La interfície ha de ser neta, accessible i responsiva en dispositius habituals
(d'escriptori i mòbil). Els formularis i accions d'edició han d'incloure
validació clara abans de desar qualsevol dada. Els errors s'han de mostrar de
forma comprensible per a l'usuari i no s'ha de persistir cap estat invàlid.

### V. Restricció d'Abast i Zero Dependències
Queda prohibida la instal·lació o incorporació de llibreries de tercers
(incloent-hi React, Bootstrap, jQuery o equivalents). Només es permeten APIs
natives del navegador i recursos propis del projecte. Qualsevol proposta que
introdueixi una dependència externa s'ha de rebutjar per incompliment de la
constitució.

## Restriccions d'Arquitectura

- L'estructura del projecte ha de mantenir fitxers separats per HTML, CSS i JS.
- La lògica de persistència ha d'estar encapsulada en mòduls/funcions dedicats,
  no escampada per la interfície.
- Les dades desades a `localStorage` han de tenir un format JSON estable i
  validat abans d'escriure.
- No s'han d'afegir serveis externs, CDN de frameworks ni scripts de tercers.
- Els canvis visuals han de respectar accessibilitat bàsica: contrast llegible,
  focus visible, etiquetes de formulari i navegació per teclat.

## Flux de Qualitat i Validació

- Abans de considerar una funcionalitat completa, cal verificar manualment el
  flux principal i els casos d'error al navegador.
- Tota entrada d'usuari ha de validar-se abans de desar-se a `localStorage`.
- Les modificacions de codi han de mantenir la separació HTML/CSS/JS i no
  introduir dependències prohibides.
- Les revisions han de comprovar: semàntica HTML, responsivitat, accessibilitat
  bàsica, persistència correcta i absència de regressions en dades existents.
- Si es detecta una violació d'aquests principis, la correcció té prioritat
  sobre noves funcionalitats.

## Governance

Aquesta constitució preval sobre qualsevol altra pràctica o convenció del
projecte. Qualsevol canvi de comportament, estructura o funcionalitat ha de
complir els principis anteriors.

Esmenes:
- Tota esmena ha de deixar constància al fitxer `.specify/memory/constitution.md`,
  incloent-hi la data d'última modificació i el motiu del canvi.
- Els canvis que trenquin principis existents o en redefineixin el significat
  requereixen un increment MAJOR de versió.
- L'addició d'un principi nou o una ampliació material de governança requereix
  un increment MINOR.
- Correccions de redacció, aclariments o canvis no semàntics requereixen un
  increment PATCH.

Revisió de compliment:
- Qualsevol pla, especificació o implementació ha de verificar explícitament la
  conformitat amb aquesta constitució.
- Les excepcions només s'accepten si es documenten, es justifiquen i s'aproven
  de forma explícita en la feina corresponent; per defecte, no hi ha excepcions.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11

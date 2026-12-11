# Quickstart / Proves Manuals: Gestió de Préstecs d'Equipament d'Aula

**Objectiu**: validar end-to-end els fluxos principals i les regles de negoci crítiques.

## Prerequisits

- Navegador modern (Chrome/Firefox/Edge).
- Projecte amb els fitxers: `index.html`, `css/styles.css`, `js/storage.js`, `js/app.js`.
- No cal instal·lar dependències ni compilar.

## Execució

1. Obre `index.html` al navegador (doble clic o servidor estàtic local opcional).
2. Obre DevTools (F12) > Application/Emmagatzematge > Local Storage per inspeccionar la clau `gestor-prestecs-aula-v2`.
3. (Opcional) Neteja estat previ: `localStorage.removeItem('gestor-prestecs-aula-v2')` i recarrega.

## Proves

### P1 - Alta d'equip vàlid
- Acció: afegeix equip `PORT-01`, `Portàtil Dell Latitude`, `Portàtils`.
- Esperat: apareix a la taula amb estat `Disponible`; missatge d'èxit; formulari net; comptador disponibles +1.
- Verificació dades: a localStorage hi ha 1 element a `equips` amb `codiNormalitzat: "PORT-01"`.

### P2 - Codi duplicat (regla crítica)
- Acció: intenta afegir ` port-01 ` (amb espais/minúscules).
- Esperat: alta rebutjada, missatge clar "Ja existeix un equip amb aquest codi" (o equivalent); no es crea cap registre nou; `equips.length` segueix igual.

### P3 - Validació de camps d'equip
- Acció: deixa codi/nom/categoria buits i envia.
- Esperat: no es desa res; es mostren errors per camp.

### P4 - Registrar préstec vàlid
- Acció: sobre `PORT-01` (Disponible), prem "Prestar"; introdueix alumne `Anna Puig`, grup `1r DAM A`, data/hora sortida vàlida; confirma.
- Esperat: es crea préstec actiu; l'equip passa a `Prestat`; apareix a "Préstecs actius" amb alumne/grup/sortida; desapareix opció de prestar.

### P5 - Bloqueig de préstec en equip prestat (regla crítica)
- Acció: intenta prestar de nou `PORT-01` (ja prestat).
- Esperat: operació no disponible o rebutjada amb missatge "L'equip ja està prestat"; no es crea segon préstec actiu; estat segueix `Prestat`.

### P6 - Validació de camps de préstec
- Acció: obre préstec i deixa nom/grup/data buits.
- Esperat: no es desa; errors visibles; sense canvis a localStorage.

### P7 - Retorn vàlid
- Acció: a "Préstecs actius", prem "Retornar" per `PORT-01`, introdueix data/hora devolució >= sortida, confirma.
- Esperat: préstec passa a historial amb sortida i devolució; equip torna a `Disponible`; comptadors actualitzats.

### P8 - Devolució invàlida
- Acció: intenta retornar amb data devolució anterior a sortida.
- Esperat: rebuig amb missatge clar; el préstec continua actiu.

### P9 - Eliminació amb préstec actiu bloquejada (regla crítica)
- Acció: crea/préstec actiu sobre un equip i intenta eliminar-lo.
- Esperat: eliminació bloquejada amb missatge indicant que cal retornar-lo abans; l'equip continua existint.

### P10 - Eliminació d'equip sense préstec actiu
- Acció: elimina un equip `Disponible` sense préstec actiu.
- Esperat: demana confirmació; després de confirmar desapareix de l'inventari; si tenia historial retornat, l'historial conserva el snapshot.

### P11 - Filtres i consulta
- Acció: crea equips de categories/estats diferents; filtra per `Disponible`, per categoria i per text.
- Esperat: la taula mostra només coincidències; netejar filtre restaura vista.

### P12 - Persistència
- Acció: després de P1-P7, recarrega la pàgina (F5).
- Esperat: equips i préstecs (actius/retornats) es mantenen igual.

### P13 - Estat buit
- Acció: amb estat inicial buit.
- Esperat: missatge d'estat buit comprensible a inventari/préstecs/historial.

### P14 - Dades corruptes
- Acció: a DevTools posa `localStorage.setItem('gestor-prestecs-aula-v2','{mal json')` i recarrega.
- Esperat: l'app no peta; mostra avís de dades corruptes/reinici; l'estat queda buit i usable; còpia de seguretat `gestor-prestecs-aula-v2__corrupt_backup` creada.

### P15 - Accessibilitat/responsiu bàsic
- Acció: prova amb amplada mòbil (~375px) i navegació per teclat (Tab/Enter/Espai).
- Esperat: sense overflow crític; focus visible; labels associats; controls operables per teclat.

## Criteri d'acceptació

Totes les proves P1-P15 passen i no hi ha errors de consola durant els fluxos normals.

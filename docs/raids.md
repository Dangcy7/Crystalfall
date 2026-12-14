# Raids y defensa de la ciudad

## 1. Visión general

Las raids serán incursiones de fuerzas hostiles que intentarán atacar la ciudad central.

Su objetivo principal será alcanzar y destruir el cristal situado en el centro de la ciudad.

Este sistema busca convertir la defensa de la ciudad en una actividad importante durante toda la campaña, dando utilidad a las construcciones defensivas, los NPC, las caravanas y la cooperación entre jugadores.

La dificultad de cada raid dependerá de la etapa actual de la campaña.

## 2. Anuncio y preparación

Las incursiones no aparecerán de manera completamente inesperada.

Antes de cada raid, los jugadores recibirán un aviso de que se ha detectado una fuerza hostil acercándose a la ciudad.

Esto permitirá:

- Preparar las defensas.
- Organizar a los jugadores.
- Reparar o reforzar estructuras.
- Preparar equipamiento y suministros.
- Decidir cómo enfrentar a los invasores.

El tiempo de preparación queda pendiente de balance.

## 3. Aparición y simultaneidad de eventos

Las raids podrán ocurrir desde las primeras etapas de la campaña. Su aparición será aleatoria y no dependerá de un calendario fijo.

### Primera raid

- Si todavía no ocurrió ninguna raid, la derrota del primer jefe de hierro activa obligatoriamente el anuncio de la primera.
- La derrota del jefe funciona como condición para activar el evento; no significa que el jefe provoque directamente el ataque.
- La primera raid también servirá como introducción al sistema. Se explicará a los jugadores que la ciudad y el cristal estarán expuestos a futuros ataques.
- Será una raid real y podrá dañar o destruir el cristal.

### Raids posteriores

- Después de la primera raid, las siguientes aparecerán de forma aleatoria.
- No existe un periodo de descanso obligatorio entre raids.
- Puede comenzar una nueva raid aunque otra siga activa.
- Cada raid conserva la dificultad correspondiente a la etapa actual de la campaña.
- La coincidencia de varias raids no aumenta automáticamente la fuerza individual de cada una.

### Independencia de eventos y caravanas

- Las raids y las caravanas funcionan mediante sistemas de aparición independientes.
- La presencia de una raid no impide la llegada de caravanas, y viceversa.
- Puede haber varias caravanas de distintos tipos al mismo tiempo.
- Pueden coincidir varias raids y caravanas.
- La aparición de un evento no cancela ni retrasa automáticamente los demás.

### Eventos especiales futuros

Se contempla incorporar acontecimientos especiales con probabilidades de aparición más bajas. No forman parte de las reglas iniciales y se diseñarán posteriormente.

Las probabilidades, los intervalos de aparición y los límites técnicos de entidades quedan pendientes de implementación y pruebas de rendimiento.

## 4. Aparición de los enemigos

Los enemigos aparecerán a cierta distancia de la ciudad.

Nunca deberán aparecer directamente junto al cristal central.

Esto permitirá que los jugadores puedan salir a interceptarlos antes de que alcancen las murallas.

Los enemigos avanzarán físicamente hacia el centro de la ciudad, donde se encuentra su objetivo.

La raid no consistirá únicamente en eliminar enemigos que aparecen alrededor de los jugadores: los invasores deberán desplazarse y representar una amenaza real para la ciudad.

## 5. Objetivo de los invasores

El objetivo de las fuerzas hostiles será alcanzar y dañar el cristal central.

El cristal tendrá una gran cantidad de vida, pero podrá recibir daño de manera normal.

No contará con una barrera invulnerable ni dependerá de una protección física propia para evitar los ataques.

Cada vez que los enemigos consigan dañarlo, se reducirá el tiempo restante del mundo.

Si una incursión es detenida antes de que los enemigos dañen el cristal, no se perderá tiempo restante.

Si los enemigos consiguen destruirlo, comenzará el evento final del mundo, documentado en `endgame.md`.

Los jugadores también podrán destruir voluntariamente el cristal cuando quieran iniciar el desenlace de la campaña.

## 6. Defensas de la ciudad

La ciudad podrá contar con construcciones destinadas a detener o retrasar a los invasores.

Entre las posibilidades contempladas se encuentran:

- Murallas.
- Puertas reforzadas.
- Torres defensivas.
- Ballestas.
- Trampas.
- Barricadas.
- Otros mecanismos de defensa.

Las defensas se situarán principalmente en las puertas y los alrededores de la ciudad.

Su función será dificultar el avance de los enemigos y dar tiempo a los jugadores para intervenir.

Las posibilidades de mejora de las defensas todavía no están definidas.

## 7. Dificultad y progresión

La dificultad de cada raid estará determinada por la etapa actual del mundo.

En las primeras etapas aparecerán grupos relativamente sencillos.

En etapas posteriores podrán aparecer enemigos más peligrosos, capaces de superar las defensas habituales.

Se contempla incorporar:

- Enemigos especializados.
- Unidades capaces de destruir defensas.
- Oleadas más numerosas.
- Enemigos con funciones específicas.
- Jefes que lideren determinadas incursiones.

Los tipos de enemigos, sus habilidades y sus estadísticas quedan pendientes de diseño.

La existencia de varias raids simultáneas no modifica por sí misma la dificultad individual de cada una.

## 8. Participación de caravanas y habitantes

Las caravanas que se encuentren en la ciudad durante una raid podrán participar en su defensa.

Podrán luchar junto a los jugadores y también sufrir pérdidas si los invasores consiguen alcanzarlas.

Los habitantes y establecimientos de la ciudad podrán verse afectados por las incursiones.

El comportamiento exacto de los NPC durante una raid y las consecuencias de sus posibles pérdidas quedan pendientes.

## 9. Condiciones de victoria y derrota

La defensa tendrá dos resultados principales:

**Victoria**
- Los invasores son derrotados.
- El cristal no recibe daño.
- No se pierde tiempo restante del mundo.

**Daño al cristal**
- Los invasores consiguen alcanzar y dañar el cristal.
- Se reduce el tiempo restante del mundo.
- Los jugadores todavía pueden detener la incursión antes de que el cristal sea destruido.

**Destrucción del cristal**
- Si los invasores destruyen el cristal, comienza el evento final del mundo.

## 10. Principios de diseño

- Las raids deben ser anunciadas y permitir preparación.
- Pueden aparecer desde las primeras etapas de la campaña.
- La primera raid se activa obligatoriamente después de derrotar al primer jefe de hierro, si todavía no ha ocurrido ninguna.
- Las raids posteriores aparecen aleatoriamente y no tienen un periodo de descanso obligatorio.
- Pueden coexistir varias raids y caravanas; sus sistemas de aparición son independientes.
- Los enemigos deben aparecer a una distancia suficiente de la ciudad.
- Los invasores deben avanzar físicamente hacia el cristal.
- La defensa debe permitir intervención tanto dentro como fuera de las murallas.
- Las construcciones defensivas deben tener una utilidad real.
- La dificultad individual de cada raid depende de la etapa del mundo, no de cuántos eventos coincidan.
- Las caravanas y los habitantes deben poder participar en los acontecimientos.
- Las incursiones deben representar una amenaza real sin convertirse en un evento inevitablemente frustrante.

## 11. Aspectos pendientes

- Frecuencia y probabilidades de aparición de las raids posteriores.
- Tiempo de preparación.
- Cantidad y composición de los enemigos.
- Tipos y habilidades de unidades invasoras.
- Estadísticas y resistencia de los enemigos.
- Daño que pueden causar al cristal.
- Cantidad de tiempo que se pierde por cada daño.
- Sistema de construcción y mejora de defensas.
- Comportamiento de los NPC durante las incursiones.
- Consecuencias de las pérdidas de habitantes y caravanas.
- Límites técnicos de entidades y eventos simultáneos.
- Compatibilidad con los mods de combate, estructuras y entidades.

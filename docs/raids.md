# Raids y defensa de la ciudad

## 1. Visión general

Las raids serán incursiones de fuerzas hostiles que intentarán atacar la ciudad central.

Su objetivo principal será alcanzar y destruir el cristal situado en el centro de la ciudad.

Este sistema busca convertir la defensa de la ciudad en una actividad importante durante toda la campaña, dando utilidad a las construcciones defensivas, los NPC, las caravanas y la cooperación entre jugadores.

La dificultad de cada raid queda fijada por la etapa global de la campaña en el momento en que aparece. Si la campaña avanza mientras la raid sigue activa, no se reajustan sus enemigos, estadísticas ni recompensas. Las raids nuevas utilizan la etapa global vigente al aparecer.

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
- Cada raid conserva la dificultad correspondiente a la etapa global en la que comenzó, aunque la campaña avance mientras siga activa. Las raids nuevas utilizan la etapa global vigente al aparecer.
- La etapa de aparición debe poder identificarse durante toda la vida de la raid; no se reajustan retroactivamente enemigos, estadísticas ni recompensas.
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

El cristal no tendrá una barra de vida ni un valor de integridad independiente. Cada golpe que reciba reducirá directamente el tiempo restante del mundo en función del daño real final que haya recibido. La equivalencia numérica entre daño y tiempo queda pendiente de balance.

No se ha definido un sistema de reparación del cristal. La defensa consiste en impedir que los invasores lo alcancen y dañen.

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

La dificultad de cada raid queda fijada por la etapa global del mundo en el momento de su aparición. Las raids activas conservan esa dificultad hasta terminar, aunque la campaña avance; las nuevas raids utilizan la etapa vigente al aparecer.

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

## 9. Resolución de una raid

Una raid termina cuando ya no quedan entidades asociadas, ya sea porque fueron derrotadas, eliminadas o se rindieron conforme a la regla de rendición.

Los golpes que el cristal haya recibido durante la incursión reducen el tiempo restante del mundo de forma permanente; terminar la raid no restaura ese tiempo.

Si el tiempo restante llega a cero, el cristal se considera destruido y comienza el colapso descrito en `endgame.md`. La derrota de los invasores no inicia por sí misma el colapso si todavía queda tiempo.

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


## 12. Seguimiento y persistencia de raids

Cada raid activa tendrá una identidad propia para distinguir eventos simultáneos. Crystalfall conservará únicamente la información necesaria para coordinarla: identificador, estado, etapa global en la que apareció, zona de aparición, objetivo (el cristal), cantidad inicial de enemigos y seguimiento de las entidades asociadas. No se duplicarán datos que Minecraft ya guarda para cada entidad, como posición, vida o inventario.

Las entidades participantes deberán poder identificarse como integrantes de una raid desde el inicio. El seguimiento debe detectar tanto muertes normales como eliminaciones externas o desapariciones (por ejemplo, intervenciones administrativas), para evitar que una raid quede activa indefinidamente cuando ya no quedan enemigos asociados.

Si no queda ninguna entidad asociada, la raid termina inmediatamente. Al eliminarse más del 50 % de las entidades iniciales, se habilita la posibilidad de rendición. Si después de habilitarla transcurre el periodo definido sin nuevas eliminaciones, las entidades restantes se rinden o desaparecen y la raid termina. No habrá una animación de retirada. El periodo exacto y el comportamiento preciso de su reinicio ante nuevas eliminaciones quedan pendientes de cerrar.

Los datos de una raid se conservan mientras esté activa y se eliminan al finalizar. No se ha definido un historial permanente de raids completadas.

## 13. Pausa y carga del mundo

El mundo se pausa cuando no hay jugadores conectados: no avanzan raids, temporizadores ni otros eventos. Al volver a entrar un jugador, continúan desde el estado anterior. Si los chunks de una zona se descargan, las entidades dejan de simularse y continúan cuando los chunks vuelven a cargarse; se aprovechará la persistencia normal de Minecraft en lugar de crear una simulación paralela de enemigos fuera de los chunks cargados.


# Endgame y final de campaña

## 1. Visión general

El final de la campaña estará relacionado con el cristal central de la ciudad.

El cristal representa el tiempo y la estabilidad que le quedan al mundo.

Durante la campaña, las raids podrán dañarlo y reducir progresivamente el tiempo restante.

El cristal no tendrá vida ni integridad propia: las incursiones reducen directamente el tiempo restante del mundo en función del daño real recibido. Cuando ese tiempo llega a cero, el cristal se considera destruido y comienza el evento final. Los jugadores también podrán destruir voluntariamente el cristal para iniciar el desenlace.

Este desenlace busca reunir los diferentes sistemas del modpack en un último desafío cooperativo.

## 2. Destrucción del cristal

El cristal central podrá ser destruido de dos maneras:

- Los enemigos consiguen destruirlo durante una raid.
- Los propios jugadores deciden destruirlo voluntariamente.

Su destrucción no finalizará inmediatamente el mundo.

En su lugar, dará comienzo una etapa de colapso.

## 3. Colapso del mundo

Después de destruirse el cristal, el mundo entrará en una fase final de preparación.

Se producirán cambios ambientales para representar que el mundo está llegando a su fin.

Entre los efectos contemplados se encuentran:

- Cambios en el cielo y la iluminación.
- Partículas y efectos ambientales.
- Cambios en el sonido y la atmósfera.
- Reacciones de los habitantes.
- Avisos a los jugadores indicando que el mundo está llegando a su fin.

Esta etapa comienza con un periodo de preparación anunciado a todos los jugadores. Se comunicará lo que está ocurriendo y qué amenaza se aproxima para que puedan prepararse.

Después del periodo de preparación aparecen las primeras oleadas de enemigos. El jefe final aparece al final de esa secuencia. La duración de la preparación, composición y cantidad de oleadas quedan pendientes.

## 4. Jefe final

Durante el colapso aparecerá el jefe final de la campaña.

Será el enemigo más poderoso al que se hayan enfrentado los jugadores.

A diferencia de un jefe convencional, no permanecerá necesariamente en una arena esperando a los jugadores.

Su objetivo principal será avanzar físicamente hacia el lugar donde se encontraba el cristal central. No será un jefe que espere obligatoriamente en una arena.

Si una entidad o jugador lo ataca, el jefe deberá detener su avance para combatir la amenaza. Cuando deje de tener amenazas que atender, retomará su avance hacia el objetivo. Los jugadores deberán derrotarlo antes de que alcance el punto de pérdida.

## 5. Enfrentamiento final

El combate será una última defensa cooperativa.

Los jugadores tendrán que coordinarse y utilizar los recursos que hayan conseguido durante la campaña.

Los sistemas del modpack deberán tener relevancia en este enfrentamiento:

- Las armas y armaduras obtenidas durante la progresión.
- Las profesiones y sus ventajas.
- Los alimentos y preparaciones del cocinero.
- Los recursos y equipamientos fabricados.
- Los servicios desbloqueados en la ciudad.
- Los NPC y las caravanas que puedan participar.
- Las defensas y preparativos realizados durante la campaña.

El objetivo será impedir que el jefe llegue al centro de la ciudad.

## 6. Resultados del enfrentamiento

Existen dos resultados principales.

### Victoria

Si los jugadores reducen la vida del jefe a cero antes de que alcance el punto de pérdida:

- El mundo sobrevive.
- La campaña termina con éxito.
- Los NPC reaccionan a la victoria mediante diálogos o animaciones.
- Los jugadores pueden continuar utilizando el mundo si así lo deciden; la victoria no los obliga a abandonar la partida.
- Podrá contemplarse una etapa de reconstrucción posterior, todavía sin definir.

La reconstrucción todavía no está definida.

### Derrota

Si el jefe consigue llegar al punto de pérdida (la ubicación del antiguo cristal):

- La campaña finalizará como una derrota.
- Se bloqueará el acceso normal y la continuación de la campaña.
- El mundo y sus archivos se conservarán; no se borrará automáticamente.

## 7. Estado del mundo después del final

El mundo no será eliminado automáticamente después de la derrota. Sus archivos, construcciones e información de campaña se conservarán.

Después de una derrota, los jugadores normales podrán entrar únicamente en un modo de observación, sin continuar la campaña ni modificar el mundo. Se contempla un acceso administrativo separado para mantenimiento, inspección o recuperación. La solución técnica concreta deberá investigarse y probarse en Forge y en los entornos de servidor y mundo individual.

La derrota debe persistir aunque el servidor se cierre o reinicie. No se permitirá eludir el bloqueo normal simplemente reconectándose con otro personaje.

## 8. Principios de diseño

- La destrucción del cristal debe iniciar una fase final, no terminar inmediatamente la partida.
- El colapso debe comunicar visualmente la gravedad del acontecimiento.
- El jefe final debe representar el mayor desafío de la campaña.
- El enemigo avanzará físicamente hacia el centro.
- Los jugadores tendrán una oportunidad de detenerlo.
- Los sistemas desarrollados durante la campaña deberán tener utilidad en el enfrentamiento.
- El resultado dependerá de la capacidad de los jugadores para defender el centro.
- La partida terminada debe conservarse y no eliminarse automáticamente.

## 9. Aspectos pendientes

- Duración de la fase de colapso.
- Apariencia y habilidades del jefe final.
- Velocidad y comportamiento de avance.
- Condiciones exactas de derrota.
- Participación de NPC y caravanas.
- Posibles recompensas por la victoria.
- Reconstrucción después de sobrevivir.
- Bloqueo técnico del mundo después de la derrota.
- Presentación del resultado final de la campaña.

## 10. Criterios de estado y persistencia

El estado del final de campaña debe mantenerse mínimo y evitar indicadores duplicados. El tiempo restante del cristal es el dato canónico durante la campaña; al llegar a cero, el cristal se considera destruido y comienza el colapso. La fase actual del evento debe poder recuperarse tras cerrar el mundo. El jefe final conserva su propio estado de entidad (vida y posición); la victoria se determina cuando su vida llega a cero y la derrota cuando alcanza el punto de pérdida. No se crearán contadores o banderas redundantes si pueden derivarse de esos estados, salvo que las pruebas técnicas demuestren que hace falta un marcador persistente para impedir repetir el resultado o eludir el bloqueo.

Después de la victoria, el mundo sigue siendo jugable por decisión de los jugadores. Después de la derrota, el mundo se conserva y el acceso normal pasa a modo de observación; el acceso administrativo queda reservado para mantenimiento. La implementación de estas restricciones es un asunto técnico pendiente, no una característica ya implementada.

## 11. Aspectos pendientes añadidos

- Duración del periodo de preparación.
- Número, composición y ritmo de las oleadas previas al jefe.
- Comportamiento de selección de amenazas y reanudación del avance del jefe.
- Presentación de la victoria mediante diálogos o animaciones de NPC.
- Modo de observación tras la derrota y acceso administrativo.
- Protección del bloqueo frente a reconexiones y reinicios.

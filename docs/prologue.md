# Prólogo

## Propósito

El prólogo es la introducción jugable al mundo. Se desarrolla en una pequeña mazmorra inicial que enseña mecánicas mediante la exploración, los recursos básicos, los obstáculos, los enemigos y las pistas ambientales. También puede presentar fragmentos de la historia del mundo sin recurrir a un tutorial invasivo.

El prólogo no cuenta como una etapa de la progresión principal.

## Estructura y acceso

- Existe una única mazmorra de prólogo dentro del mundo.
- Cada jugador que entra por primera vez aparece en esta mazmorra.
- La estructura permanece en el mundo para que futuros jugadores puedan completar el prólogo.
- La mazmorra debe estar protegida frente a la destrucción o alteración que impida su funcionamiento, sin bloquear las interacciones necesarias para completarla.
- El jugador nuevo no puede salir de la mazmorra hasta derrotar al jefe del prólogo.
- Tras completar el prólogo, su punto de aparición pasa a ser la ciudad.

## Encuentro con el jefe

- El jefe aparece cuando un jugador entra en la sala destinada al encuentro.
- Varios jugadores nuevos pueden completar el prólogo juntos y enfrentarse al jefe como grupo.
- Si solo hay un jugador, podrá enfrentarlo en solitario.
- El encuentro adapta las estadísticas o mecánicas del jefe según la cantidad de jugadores presentes dentro de un radio determinado.
- La finalización del prólogo se registra individualmente: quienes ya lo completaron no necesitan repetirlo.

## Solicitud de ayuda

Un jugador que todavía no haya completado el prólogo puede solicitar ayuda desde la mazmorra.

- La solicitud puede ser aceptada voluntariamente por un jugador que ya haya completado el prólogo.
- Al aceptar, el veterano es transportado a la mazmorra para ayudar.
- El veterano puede participar en el combate, aconsejar o prestar otro tipo de ayuda.
- El veterano puede abandonar la mazmorra cuando quiera utilizando su objeto de retorno a la ciudad.
- La salida del veterano no debe cancelar por sí misma el encuentro ni impedir que los jugadores nuevos continúen.

## Decisiones técnicas pendientes

- Definir cómo detectar y contar a los jugadores dentro del radio del jefe.
- Determinar qué estadísticas y mecánicas cambian según el tamaño del grupo, y establecer sus límites.
- Definir cómo se activa, mantiene y finaliza el encuentro si todos los jugadores salen de la sala.
- Diseñar el sistema de solicitudes de ayuda, su visibilidad y la aceptación por parte de veteranos.
- Implementar el transporte de los veteranos y comprobar cómo interactúa con el objeto de retorno.
- Registrar de forma fiable la finalización individual del prólogo y actualizar el punto de aparición.
- Definir las protecciones de la estructura y las interacciones permitidas.

Estos detalles quedan abiertos para la fase de implementación y pruebas; no se fijan valores numéricos ni soluciones técnicas en esta etapa.

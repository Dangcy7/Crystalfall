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
- Al derrotar al jefe se abre un portal o salida que transporta al jugador a la ciudad; no es una puerta de viaje de ida y vuelta.
- Al completar el prólogo, la ciudad pasa a ser el punto de reaparición predeterminado del jugador. El punto se establece en una zona designada de la ciudad.
- Si el jugador no tiene un punto de reaparición personal válido, reaparecerá en la ciudad.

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
- El veterano puede abandonar la mazmorra cuando quiera utilizando la Piedra Hogar, que siempre lo transporta a la ciudad. La Piedra Hogar registra el lugar desde el que se utilizó para permitir un regreso posterior mediante un objeto de retorno al último origen.
- La salida del veterano no debe cancelar por sí misma el encuentro ni impedir que los jugadores nuevos continúen.

## Decisiones técnicas pendientes

- Definir cómo detectar y contar a los jugadores dentro del radio del jefe.
- Determinar qué estadísticas y mecánicas cambian según el tamaño del grupo, y establecer sus límites.
- Definir cómo se activa, mantiene y finaliza el encuentro si todos los jugadores salen de la sala.
- Diseñar el sistema de solicitudes de ayuda, su visibilidad y la aceptación por parte de veteranos.
- Implementar el transporte de los veteranos y comprobar cómo interactúa con la Piedra Hogar y el retorno al último origen.
- Registrar de forma fiable la finalización individual del prólogo y actualizar el punto de aparición.
- Definir las protecciones de la estructura y las interacciones permitidas.

Estos detalles quedan abiertos para la fase de implementación y pruebas; no se fijan valores numéricos ni soluciones técnicas en esta etapa.


## Reaparición y retorno después del prólogo

- Las camas conservan su funcionamiento vanilla: pueden establecer puntos de reaparición personales sin nuevas restricciones de Crystalfall.
- Si una cama deja de existir o su punto deja de ser válido, se aplica el comportamiento habitual de Minecraft y el jugador vuelve al punto predeterminado de Crystalfall, situado en la ciudad.
- La Piedra Hogar siempre transporta a la ciudad; no permite configurar otro destino.
- Cada uso de la Piedra Hogar guarda o reemplaza el último origen del jugador (dimensión y coordenadas X/Y/Z).
- Un objeto o consumible de retorno permite volver a ese último origen y puede reutilizarse. El registro permanece hasta que otro uso de la Piedra Hogar lo reemplaza.
- El objeto de retorno no funciona si el jugador todavía no tiene un origen registrado. Estos objetos se prevén para etapas posteriores y tendrán un coste elevado; su obtención y balance están pendientes.
- No se necesita un objeto separado para salir del prólogo: la salida es el portal que transporta a la ciudad.

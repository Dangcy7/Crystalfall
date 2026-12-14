# Datos compartidos del mundo

## 1. Propósito y principios

Este documento describe la información compartida que Crystalfall necesita conservar para mantener la coherencia de la campaña y sus sistemas.

Se aplican estos principios:

- Guardar únicamente información que deba persistir o coordinar una mecánica.
- No duplicar datos que Minecraft ya guarda de forma fiable para entidades, chunks, inventarios o estructuras.
- Calcular los estados derivados a partir de hitos o datos canónicos, en lugar de guardar contadores redundantes.
- Delegar a mods independientes los sistemas que les pertenecen.
- Pausar el avance del mundo y sus temporizadores cuando no haya jugadores conectados.

## 2. Progresión global e hitos permanentes

El mundo conservará los hitos permanentes que habilitan etapas, materiales, dimensiones y sistemas de campaña.

Ejemplos:

- Primera derrota de los jefes que desbloquean hierro, oro y diamante.
- Desbloqueo del Nether y del Netherite.
- Hitos de jefes y objetos especiales que habilitan etapas posteriores.
- Activación global del acceso al End.
- Inicio del colapso.

La etapa global se calcula a partir de estos hitos. No se guardará un contador de etapa independiente que duplique esa información.

Una derrota posterior de un jefe ya registrado no reactiva el hito ni duplica el desbloqueo. Los jefes pueden volver a derrotarse y entregar botín o experiencia normal.

No se registra la participación ni el número de derrotas de cada jugador. El acceso al End es global: cuando los ojos especiales activan el portal, queda disponible para todos. No se duplica ese estado mediante permisos individuales si el propio portal ya representa que está activo.

## 3. Ciudad: cristal y tiempo del mundo

El cristal central no tiene una barra de vida ni una integridad independiente.

El dato canónico es el tiempo restante del mundo. Cada golpe al cristal durante una raid reduce directamente ese tiempo según el daño real final recibido. La equivalencia numérica entre daño y tiempo está pendiente de balance.

Cuando el tiempo llega a cero, el cristal se considera destruido y comienza el colapso. Los jugadores también pueden destruirlo voluntariamente para iniciar el final de campaña.

No se ha definido un sistema de reparación del cristal.

## 4. Ciudad: NPC e instalaciones

El mundo debe conservar la identidad de los NPC incorporados, su disponibilidad y los desbloqueos asociados.

### NPC

- Los NPC tienen métodos propios de incorporación: rescates, entregas, materiales o hitos.
- Solo dos NPC concretos podrán llegar mediante los umbrales de prosperidad. Sus identidades y umbrales quedan pendientes.
- Si un NPC muere o queda derrotado durante una raid, deja de estar disponible temporalmente.
- El NPC reaparece automáticamente después de un periodo razonable.
- Conserva su identidad, profesión y desbloqueos; no se repite la misión de incorporación.
- El temporizador de reaparición se pausa cuando no hay jugadores conectados.
- La duración y las condiciones exactas de reaparición quedan pendientes.

No se guardarán estados duplicados si la disponibilidad puede deducirse de la entidad presente y de un único temporizador o registro de recuperación.

### Edificios e instalaciones

La ciudad tiene una estructura fija y edificios predefinidos. Una instalación puede existir físicamente aunque esté dañada, vacía, cerrada o todavía no sea funcional.

Debe distinguirse el estado físico del edificio de la presencia de su NPC y de la disponibilidad del servicio. Se conservará solo la información necesaria para restaurar el estado y determinar qué servicio está disponible; los estados que puedan deducirse no se duplicarán.

## 5. Prosperidad global

La prosperidad es un contador global cuyo único propósito es alcanzar umbrales que permitan atraer a dos NPC concretos a la ciudad.

Aumenta exclusivamente por compras realizadas por jugadores a comerciantes permanentes de la ciudad y a caravanas. Las ventas de jugadores a NPC no aumentan la prosperidad.

La contabilización de compras a caravanas requiere una integración opcional con el mod independiente de caravanas. Los umbrales y la cantidad de prosperidad concedida por cada compra quedan pendientes.

La prosperidad no desbloquea directamente edificios, instalaciones ni servicios.

## 6. Parcelas y propiedad

Las parcelas de la ciudad son predefinidas; no existe reclamación libre de cualquier terreno.

Para cada parcela se necesita conservar la información canónica que permita identificarla y protegerla:

- Identificador estable.
- Dimensión y ubicación/límites.
- Propietario mediante UUID, si está reclamada.
- Estado de disponibilidad o publicación en venta.
- Precio cuando esté a la venta.
- Información necesaria para permisos y protección, si no la administra por completo el mod de protección.

El jugador conserva en sus datos individuales referencias a las parcelas que posee.

El propietario puede publicar su parcela en venta y fijar libremente el precio. La compraventa se realiza automáticamente mediante la interfaz comercial: el comprador paga, el vendedor recibe el importe y la propiedad cambia al comprador.

La transferencia debe ser atómica: si no se puede completar toda la operación, no se transfiere ni el dinero ni la propiedad. Crystalfall administra la propiedad y la transacción; un mod externo podrá administrar la protección física si ofrece una integración fiable.

Las parcelas adicionales de la ciudad se compran a un precio establecido. No hay costes de mantenimiento en la primera versión.

## 7. Raids activas

Crystalfall puede tener varias raids simultáneas. Cada raid activa necesita una identidad propia y un registro mínimo para coordinar su funcionamiento.

Información necesaria mientras la raid está activa:

- Identificador único de la raid.
- Estado del evento.
- Etapa global en la que apareció, para conservar su dificultad original.
- Zona de aparición.
- Objetivo: el cristal central.
- Cantidad inicial de entidades participantes.
- Identificación de las entidades asociadas y seguimiento de cuántas han sido eliminadas.
- Temporizador de rendición cuando corresponda.

No se copiarán al registro de raid los datos que Minecraft ya conserva para cada entidad, como vida, inventario o posición. Las entidades deberán poder identificarse como integrantes de la raid desde el inicio.

El seguimiento debe detectar muertes normales, eliminaciones externas y desapariciones. Si no queda ninguna entidad asociada, la raid termina inmediatamente.

Cuando se haya eliminado más del 50 % de las entidades iniciales, se habilita la rendición. Si después transcurre el periodo establecido sin nuevas eliminaciones, las restantes se rinden o desaparecen y la raid termina. No habrá animación de retirada. La duración y la regla exacta de reinicio del temporizador ante nuevas eliminaciones quedan pendientes.

Al finalizar una raid, su registro activo se elimina. No se ha diseñado un historial permanente de raids completadas.

Cada raid conserva la dificultad de la etapa global en la que comenzó, aunque el mundo avance mientras sigue activa. Las raids nuevas utilizan la etapa global vigente al aparecer.

## 8. Caravanas: sistema externo

Las caravanas serán administradas por un mod independiente que debe funcionar sin Crystalfall.

Crystalfall no guardará identificadores, integrantes, rutas, inventarios, presupuestos, relaciones comerciales ni estados de aparición/desaparición de caravanas. Cada aparición es temporal y única; al desaparecer, su estado interno se elimina sin historial persistente.

La integración con la economía de Crystalfall será opcional y se limitará a comunicar transacciones válidas y, cuando corresponda, las compras que contribuyen a la prosperidad. El mod de caravanas conserva la responsabilidad de su propio funcionamiento.

## 9. Colapso y resultado de campaña

El tiempo restante del cristal es el dato canónico durante la campaña. Cuando llega a cero, comienza el colapso.

El colapso tiene una preparación anunciada, primeras oleadas y, al final, la aparición del jefe definitivo. La fase actual del evento debe poder recuperarse si el mundo se cierra durante el acontecimiento, pero no se crearán indicadores duplicados si la fase puede derivarse de forma fiable.

El jefe final conserva su estado de entidad mediante los mecanismos de Minecraft. Su objetivo es llegar físicamente a la ubicación del antiguo cristal. Si una entidad o jugador lo ataca, se detiene para combatir; cuando no tenga amenazas que atender, continúa avanzando.

Los resultados se determinan por condiciones del encuentro:

- Victoria: la vida del jefe llega a cero antes de que alcance el punto de pérdida.
- Derrota: el jefe alcanza el punto de pérdida, ubicado en el antiguo cristal.

Después de la victoria, los NPC reaccionan mediante diálogos o animaciones y los jugadores pueden continuar en el mundo si lo desean.

Después de la derrota, el mundo y sus archivos se conservan. El acceso normal queda limitado a un modo de observación, sin continuar la campaña ni modificar el mundo. Se contempla un acceso administrativo separado para mantenimiento, inspección o recuperación. La implementación y la protección del bloqueo frente a reconexiones o reinicios quedan pendientes de investigación y pruebas.

No se guardarán banderas de victoria o derrota duplicadas si pueden determinarse de manera fiable a partir del estado persistente del jefe y del evento. Si las pruebas técnicas demuestran que hace falta un marcador persistente para impedir repetir el resultado o eludir el bloqueo, se añadirá el mínimo necesario.

## 10. Pausa del mundo

Cuando no haya jugadores conectados, el mundo se considera pausado para los sistemas de Crystalfall.

No avanzan:

- Raids y sus temporizadores.
- Rendición de enemigos.
- Caravanas, por la lógica propia del mod independiente.
- Temporizadores de reaparición de NPC.
- Reposición de existencias y presupuestos de comerciantes.
- Cualquier otro temporizador de campaña.

Al volver a entrar un jugador, los sistemas continúan desde el estado anterior. Los chunks descargados tampoco simulan entidades: estas continúan cuando los chunks vuelven a cargarse.

## 11. Información que no se duplica

No se almacenará en los datos del mundo de Crystalfall:

- Inventario, vida, posición o estado completo de cada entidad.
- Estado individual de camas o puntos de reaparición que Minecraft ya administra.
- Catálogo, presupuesto, ruta o relaciones internas de caravanas.
- Historial permanente de raids terminadas.
- Un contador de etapa global separado de los hitos que la determinan.
- Acceso individual al End cuando el portal global ya está activado.
- Estados redundantes de edificios, NPC o endgame que puedan calcularse de datos canónicos.

## 12. Pendientes de diseño e investigación

- Equivalencia entre daño al cristal y tiempo perdido.
- Duración de preparación del colapso y de sus oleadas.
- Cantidad y composición de las oleadas.
- Duración del temporizador de rendición y regla exacta de reinicio.
- Frecuencia y límites de raids simultáneas.
- Duración y condiciones de reaparición de NPC.
- Identidad de los dos NPC atraídos por prosperidad y sus umbrales.
- Criterios exactos y valor de prosperidad por compra.
- Dimensiones y límites de parcelas y mecanismo de protección.
- Implementación fiable y atómica de compraventa de parcelas.
- Modo de observación después de derrota y acceso administrativo.
- Compatibilidad y persistencia de los eventos en mundo individual y servidor.

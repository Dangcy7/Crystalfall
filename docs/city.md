# Ciudad central

## 1. Visión general

La ciudad central será el principal punto de encuentro y asentamiento de los jugadores durante la campaña.

Será una ciudad amurallada, compartida por todos los jugadores, que ofrecerá seguridad, servicios, comercio y espacios para construir.

La ciudad debe conservar su utilidad durante toda la progresión, desde el inicio hasta las etapas finales del mundo.

Su estructura será estable y estará definida desde el principio. La progresión modificará determinados edificios e instalaciones, pero no reorganizará toda la ciudad.

## 2. Llegada de los jugadores

Después de completar el prólogo, los jugadores llegarán a la ciudad.

Un NPC recibirá al jugador y le entregará una herramienta que permitirá reclamar una parcela de terreno como propiedad.

La salida del prólogo transporta al jugador a la ciudad. Desde ese momento, la ciudad será su punto de reaparición predeterminado, establecido en una zona designada. No se entrega un objeto de retorno del prólogo: la Piedra Hogar será un sistema separado y siempre transportará a la ciudad.

## 3. Estructura de la ciudad

La ciudad tendrá una distribución definida desde el comienzo de la campaña.

Incluirá:

- Murallas y puertas de acceso.
- Calles y caminos.
- Plaza central.
- Zonas públicas y de descanso.
- Parcelas de los jugadores.
- Almacenes y edificios de servicios.
- Espacios destinados a los comerciantes y NPC.
- Lugares reservados para futuras instalaciones.

También existirán edificios públicos desde el inicio, aunque algunos podrán encontrarse cerrados, abandonados o deteriorados.

La distribución general permanecerá estable durante la campaña.

## 4. Seguridad y protección

La ciudad será una zona segura durante la actividad normal del mundo.

- Los mobs hostiles no aparecerán naturalmente dentro de sus límites.
- Las zonas públicas serán compartidas.
- Cada jugador tendrá una parcela protegida.
- Las parcelas individuales impedirán que otros jugadores modifiquen libremente sus propiedades.

La ciudad no será invulnerable.

### Durante las raids

Las incursiones serán una excepción a la seguridad habitual.

- Los enemigos aparecerán a cierta distancia de la ciudad.
- Avanzarán físicamente hacia el cristal central.
- Los jugadores podrán interceptarlos antes de que lleguen a las murallas.
- Los enemigos podrán atravesar las defensas y entrar en la ciudad.
- El objetivo de los atacantes será alcanzar y dañar el cristal.

Las defensas de la ciudad tendrán importancia para impedir el avance de los invasores.

Los detalles de las incursiones se documentarán en el documento correspondiente.

## 5. Parcelas de los jugadores

Las parcelas de la ciudad son predefinidas y tienen límites establecidos; no se reclamará cualquier terreno libre de manera arbitraria. Cada jugador podrá adquirir una parcela disponible y utilizar la herramienta entregada al llegar a la ciudad para reclamarla. La propiedad quedará asociada a su UUID. La herramienta no crea parcelas ni permite reclamar terreno fuera del conjunto predefinido.

Un propietario podrá publicar su parcela en venta y fijar libremente el precio. La compraventa se realizará automáticamente mediante el sistema económico: el comprador paga, el vendedor recibe el importe y la propiedad cambia al comprador. La operación debe ser atómica; si no puede completarse íntegramente, no se transfiere ni el dinero ni la propiedad. El registro de propiedad y la transacción corresponden a Crystalfall; la protección física podrá delegarse a un mod externo si ofrece una integración fiable.

Si necesita más espacio, el jugador podrá adquirir otra parcela disponible. También podrá construir bases fuera de la ciudad, aunque estas no tendrán protección automática.

Durante la primera versión no existirán costes de mantenimiento ni sistemas complejos de ampliación. El precio de las parcelas adicionales, sus dimensiones y límites, y el método de protección quedan pendientes. La asignación o coste de la primera parcela también debe precisarse antes de implementar el sistema.

## 6. NPC y establecimientos

La ciudad tendrá espacios reservados para los NPC y sus establecimientos desde el comienzo.

No será necesario generar edificios nuevos en lugares improvisados cada vez que llegue un habitante.

Algunos establecimientos estarán disponibles desde el inicio, mientras que otros se encontrarán destruidos, abandonados o inaccesibles.

### Comerciantes iniciales

**Comerciante general**
- Estará disponible desde el inicio.
- Venderá comida y herramientas básicas.
- Tendrá capacidad económica e inventario limitados.

**Comerciante agrícola**
- Estará disponible desde el inicio.
- Comprará y venderá vegetales de diferentes tipos, incluidos los procedentes de mods.
- Tendrá capacidad diaria limitada.

### NPC desbloqueables

**Herrero**
- Su establecimiento fue destruido durante una raid.
- Los jugadores deberán entregar minerales, madera y dinero para reconstruirlo.
- Una vez restaurado, el herrero ofrecerá sus servicios de fabricación, reparación y reforja.

**Alquimista**
- Llegará después de derrotar un jefe y entregar materiales especiales para construir sus instalaciones.
- Permitirá acceder a determinadas herramientas y productos de alquimia.

**Encantador**
- Se encuentra prisionero en una mazmorra.
- Los jugadores deberán rescatarlo y proporcionar materiales para construir sus instalaciones.
- Permitirá desbloquear y mejorar los servicios de encantamiento.

**Minero**
- Se encuentra encerrado y custodiado en unas cuevas.
- Después de rescatarlo, se trasladará a la ciudad.
- Ofrecerá suministros y herramientas relacionados con la minería.

## 7. Llegada y crecimiento de habitantes

La ciudad podrá recibir nuevos habitantes conforme avance la campaña.

La llegada de NPC podrá depender de:

- Derrotar determinados jefes.
- Descubrir regiones.
- Conseguir materiales especiales.
- Completar encargos.
- Alcanzar determinados hitos de progresión.

Se contemplan habitantes permanentes, visitantes temporales y especialistas.

No todos los NPC estarán disponibles desde el inicio.

No existirá un sistema de amistad o afinidad con los habitantes.

La prosperidad global solo permitirá atraer a dos NPC concretos; sus identidades y umbrales quedan pendientes. Los demás NPC tendrán métodos propios de incorporación, como rescates, entregas, materiales o hitos. La prosperidad no desbloqueará directamente instalaciones ni servicios.

Si un NPC muere o queda derrotado durante una raid, dejará de estar disponible temporalmente y reaparecerá automáticamente después de un periodo razonable. Conservará su identidad, profesión y desbloqueos; no será necesario repetir su misión de incorporación. El temporizador de reaparición se detendrá cuando no haya jugadores conectados. La duración exacta y las condiciones de reaparición quedan pendientes.

## 8. Evolución visual de la ciudad

La ciudad conservará su distribución original, pero algunos establecimientos podrán cambiar según el progreso de los jugadores.

Por ejemplo:

- Una herrería destruida podrá restaurarse.
- Un establecimiento abandonado podrá recibir a su comerciante.
- Una instalación cerrada podrá habilitarse después de completar sus requisitos.

El objetivo es que el progreso de los jugadores tenga una representación visual dentro de la ciudad.

Los edificios e instalaciones podrán existir físicamente desde el inicio aunque estén dañados, vacíos, cerrados o todavía sin un NPC responsable. Debe distinguirse entre el estado físico de una instalación y la presencia/disponibilidad de su NPC o servicio. No es necesario guardar estados redundantes si pueden deducirse de otros datos.

No se pretende reconstruir o reorganizar toda la ciudad dinámicamente.

La implementación podrá utilizar estructuras o configuraciones predefinidas, según las posibilidades técnicas que encontremos.

## 9. Prosperidad y contenido futuro

La prosperidad global solo sirve para alcanzar umbrales que permiten atraer NPC a la ciudad. Los umbrales están pendientes y no determinan el desbloqueo de instalaciones.

**Casino**
- Es contenido futuro.
- Sus condiciones de desbloqueo están pendientes y no están asociadas a la prosperidad.

**Gremio**
- Permitirá acceder a encargos y actividades para los jugadores.
- Tendrá un tablón de anuncios con encargos generados automáticamente.
- Los encargos serán individuales.
- Es contenido futuro; sus condiciones de desbloqueo están pendientes y no están asociadas a la prosperidad.

## 10. Principios de diseño

- La ciudad tendrá una estructura fija desde el principio.
- Su distribución no cambiará radicalmente durante la campaña.
- Los edificios y establecimientos podrán evolucionar visualmente.
- Los NPC llegarán progresivamente.
- La ciudad será segura durante la actividad normal del mundo.
- Las raids podrán invadirla y amenazar sus instalaciones y habitantes.
- Las parcelas individuales estarán protegidas.
- Se priorizará una implementación sencilla y el aprovechamiento de mods existentes.

## 11. Aspectos pendientes

Los siguientes elementos todavía requieren investigación o decisiones posteriores:

- Dimensiones y distribución exacta de la ciudad.
- Dimensiones y límites de las parcelas.
- Sistema de protección de propiedades.
- Implementación de la Piedra Hogar y del objeto de retorno al último origen (detallados en `player-data.md`).
- Sistema técnico para restaurar edificios y cambiar sus estructuras.
- Comportamiento y protección de los NPC.
- Consecuencias de la muerte de un NPC.
- Distribución definitiva de los establecimientos.
- Implementación de las instalaciones desbloqueables.


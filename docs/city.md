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

La ciudad tendrá parcelas predefinidas con límites establecidos; no se reclamará cualquier terreno libre de manera arbitraria. Cada jugador podrá comprar una parcela disponible y reclamarla mediante la herramienta correspondiente. La propiedad quedará asociada al UUID del jugador.

Las parcelas serán individuales y estarán protegidas. Si un jugador necesita más espacio, podrá comprar otra parcela disponible mediante el precio establecido.

También podrá construir bases fuera de la ciudad, aunque estas no tendrán protección automática.

Durante la primera versión:

- No existirán costes de mantenimiento.
- No habrá sistemas complejos de ampliación.
- No se establecerán costes adicionales por mejorar o decorar las propiedades.

Las dimensiones, límites y funcionamiento técnico de las protecciones quedan pendientes.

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

## 12. Estado de instalaciones y NPC

Los edificios e instalaciones reservados pueden estar dañados, vacíos, cerrados o preparados para recibir un NPC antes de ser funcionales. La llegada de un habitante y la disponibilidad de un servicio son conceptos relacionados, pero no necesariamente el mismo estado. Se registrará únicamente la información necesaria para restaurar la instalación, identificar al NPC y determinar si el servicio está disponible; se evitarán indicadores duplicados que puedan calcularse.

Los NPC que reaparezcan después de una derrota temporal conservan su identidad, profesión y desbloqueos. Su temporizador se pausa cuando el mundo está sin jugadores conectados.

## 13. Propiedad y venta de parcelas

Las parcelas disponibles son predefinidas y tienen una ubicación y límites propios. El registro compartido del mundo debe identificar cada parcela, su propietario (UUID), su estado y los permisos/protecciones aplicables. El jugador conserva únicamente referencias a las parcelas que posee.

Un propietario podrá poner su parcela a la venta y establecer libremente el precio. La compraventa se realizará mediante el sistema de comercio y deberá transferir el dinero y la propiedad como una única operación: si una parte falla, no debe producirse una transferencia parcial ni pérdida o duplicación de dinero. La implementación de la protección podrá apoyarse en un mod externo, pero la propiedad y la transacción deberán integrarse de forma fiable con Crystalfall.

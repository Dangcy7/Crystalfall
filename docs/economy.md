# Economía

## 1. Visión general

La economía busca dar valor a la exploración, la recolección, la fabricación y el comercio.

El comercio será la principal fuente de ingresos de los jugadores. El dinero permitirá adquirir objetos, comerciar con NPC y pagar determinados servicios.

El sistema debe ser sencillo de entender y mantener. Se evitarán mecanismos económicos demasiado complejos durante la primera versión.

## 2. Sistema monetario

El dinero estará representado mediante objetos físicos que podrán almacenarse en el inventario y en cofres.

No se utilizará una interfaz bancaria ni un monedero separado.

### Denominaciones

Se utilizarán cuatro tipos de monedas:

| Moneda | Valor en cobre |
|---|---:|
| Cobre | 1 |
| Plata | 100 |
| Oro | 10.000 |
| Platino | 1.000.000 |

Cada 100 monedas de una denominación podrán convertirse automáticamente en una moneda de la denominación superior.

Ejemplo:
- 150 cobres equivalen a 1 plata y 50 cobres.
- 100 platas equivalen a 1 oro.
- 100 oros equivalen a 1 platino.

Internamente, el sistema podrá manejar el dinero mediante una unidad común de cobre para facilitar los cálculos y las transacciones.

### Almacenamiento

- Las monedas se guardan como objetos físicos.
- Podrán almacenarse en cofres.
- Se esperan cantidades grandes, por lo que será necesario permitir acumulaciones superiores al límite habitual de 64 objetos.
- El tamaño definitivo de las pilas queda pendiente.

## 3. Fuentes de ingresos

El comercio será la principal fuente de dinero.

También existirán otras fuentes:

- Botines de cofres y estructuras.
- Exploración y descubrimiento del mundo.
- Eventos.
- Encargos del gremio.
- Casino, cuando esté disponible.

Las recompensas de exploración serán irregulares y no sustituirán al comercio como principal actividad económica.

Los jugadores no comenzarán con dinero inicial. Tendrán que encontrar formas de conseguir sus primeras monedas mediante los recursos y oportunidades que ofrece el mundo.

La venta de animales vivos queda fuera del alcance inicial.

## 4. Comerciantes

Los comerciantes serán la principal vía para comprar y vender objetos.

### Interfaz de comercio

El jugador abrirá el comercio interactuando directamente con el NPC. Se utilizará una interfaz propia inspirada en RimWorld, desde la que se podrán preparar compras y ventas de varios artículos en una sola operación.

Las cantidades podrán ajustarse mediante flechas. Preparar cambios en la interfaz o cancelar la operación no modificará los inventarios ni el dinero.

Al confirmar, el sistema volverá a comprobar que el jugador dispone del dinero y los objetos necesarios, y que el comerciante conserva las existencias y el presupuesto necesarios. Si alguna condición ya no se cumple, se cancelará la operación completa: no se ejecutará una transacción parcial ni se modificarán inventarios o dinero.

La lista de venta del jugador mostrará únicamente los objetos que el comerciante acepta comprar.

### Comerciantes permanentes de la ciudad

Cada comerciante de ciudad tendrá un catálogo fijo y especializado, compuesto por una lista de objetos que vende y otra de objetos que acepta comprar. Sus existencias de venta y su presupuesto de compra serán independientes y limitados.

Los objetos comprados a los jugadores se convertirán directamente en dinero. No se almacenarán para aparecer posteriormente en el inventario comercial.

Las existencias y el presupuesto se repondrán completamente y de golpe. Todos los comerciantes de ciudad compartirán el mismo intervalo fijo de reposición. No se busca que sus fondos se agoten permanentemente.

### Caravanas

El sistema de caravanas será desarrollado como un mod independiente, capaz de funcionar sin Crystalfall. Ese mod administrará sus propias apariciones, entidades, inventarios, presupuestos y condiciones comerciales; Crystalfall no guardará ni administrará directamente esos estados.

Desde el punto de vista del diseño económico, las caravanas podrán ofrecer mercancías y condiciones comerciales diferentes según su especialidad. Estas condiciones permanecerán estables durante la existencia de cada caravana. Podrán comprar determinadas categorías de objetos en mayores cantidades. Sus presupuestos podrán ser superiores o inferiores a los de los comerciantes habituales de la ciudad, según el tipo de grupo, y podrán ofrecer mejores precios de forma moderada. No repondrán existencias ni presupuesto.

La integración con la economía de Crystalfall será opcional y deberá establecer un intercambio fiable de información/transacciones, sin convertir al mod de caravanas en una dependencia obligatoria de Crystalfall.

### Precios

Cada objeto tendrá un precio base fijo durante toda la campaña. El comerciante aplicará sus propios modificadores según si compra el objeto al jugador o se lo vende. Los comerciantes de ciudad mantendrán condiciones y precios fijos; cada caravana tendrá sus propias condiciones comerciales.

La profesión Comerciante podrá otorgar ventajas económicas. Su implementación y cómo se combinará con los modificadores de los NPC quedan pendientes.

Los descuentos por cliente frecuente se aplicarán aparte de esos modificadores: se desbloquearán de forma permanente al alcanzar umbrales de ventas individuales con un comerciante. No habrá precios dinámicos de oferta y demanda ni cambios automáticos del precio base conforme avance la campaña.

Los objetos y servicios más costosos aparecerán en etapas posteriores, manteniendo la utilidad del dinero durante toda la progresión.

### Relación comercial

Cada comerciante permanente de la ciudad registrará por separado las ventas realizadas por cada jugador. Solo las ventas del jugador aumentarán su progreso; las compras no aumentarán la relación comercial. No se guardará relación comercial ni historial permanente con caravanas, porque cada aparición es temporal e independiente.

El progreso será acumulativo y permanente. Al alcanzar ciertos umbrales, el jugador desbloqueará descuentos permanentes con ese comerciante. Los valores de los umbrales y los descuentos quedan pendientes.

## 5. Gastos y servicios

El dinero se utilizará para comprar objetos y pagar determinados servicios.

No todos los servicios requerirán dinero. Algunos se desbloquearán mediante materiales y encargos.

### Herrero

El herrero ofrecerá:

- Reparación de equipo mediante pago.
- Fabricación de armas por encargo.
- Reforja por encargo.
- Compra y venta de objetos relacionados con su especialidad.

La fabricación y la reforja también podrán realizarse directamente por los jugadores mediante sus respectivas mecánicas.

Pagar al herrero permitirá ahorrar tiempo.

La reparación será exclusiva del herrero.

### Encantador

El encantador construirá y mejorará las instalaciones de encantamiento.

Los jugadores contribuirán con materiales para desbloquear y mejorar sus servicios.

El uso de la mesa de encantamiento será compartido y no tendrá un coste monetario por utilización.

### Otros servicios

Los servicios de otros NPC podrán requerir dinero, materiales o ambos, según su función.

No se establece que todos los servicios deban cobrar por cada utilización.

## 6. Parcelas y propiedad

Las parcelas de la ciudad son predefinidas. El jugador podrá comprar una parcela disponible y reclamarla con la herramienta correspondiente; la propiedad se asociará a su UUID. Si necesita más espacio, podrá comprar otra parcela disponible mediante el precio establecido.

El propietario podrá poner una parcela a la venta y fijar libremente su precio. La compraventa se gestionará automáticamente desde la interfaz comercial: el comprador paga, el vendedor recibe el importe y la propiedad cambia al comprador. La operación debe ser atómica: si no puede completarse íntegramente, no se transfiere ni el dinero ni la propiedad. El registro de propiedad será responsabilidad de Crystalfall, mientras que la protección de bloques podrá apoyarse en un mod externo si existe una integración fiable.

También podrá construir bases fuera de la ciudad, aunque estas no tendrán protección automática.

Durante la primera versión no existirán costes de mantenimiento ni sistemas complejos de ampliación de parcelas.

## 7. Muerte y pérdida de dinero

La muerte tendrá consecuencias económicas, pero no impedirá continuar jugando.

### Reaparición

La reaparición será inmediata, sin tiempo de espera.

### Pérdida de dinero

Al morir:

- Se perderá definitivamente el 20 % del dinero que el jugador llevaba encima.
- El 80 % restante quedará en la tumba para recuperarlo.
- El dinero almacenado en cofres no se verá afectado.

La pérdida será proporcional al dinero transportado, por lo que llevar grandes cantidades supondrá un riesgo mayor.

### Sistema de tumbas

Se utilizará un mod existente para conservar los objetos del jugador después de morir.

No se desarrollará un sistema de tumbas propio ni se modificarán innecesariamente sus reglas.

Será necesario comprobar su compatibilidad con el sistema monetario y la pérdida parcial de dinero.

## 8. Gremio y encargos

El gremio será una instalación de la ciudad que ofrecerá actividades adicionales a los jugadores.

### Tablón de anuncios

Los encargos estarán disponibles mediante un tablón de anuncios.

Se generarán automáticamente con el paso del tiempo.

### Tipos de encargos iniciales

Se contemplan dos categorías principales:

**Combate**
- Eliminar cierta cantidad de criaturas.
- Derrotar determinados enemigos.

**Entrega**
- Llevar una cantidad determinada de un objeto.
- Entregar materiales o recursos específicos.

No se busca crear misiones excesivamente elaboradas. Los encargos deben aportar actividad al mundo sin añadir complejidad innecesaria.

### Progreso individual

Los encargos serán individuales:

- Cada jugador tendrá sus propios encargos.
- El progreso de un jugador no modificará el de los demás.
- Las recompensas serán individuales.
- Los jugadores podrán ayudarse a completar objetivos.

La entrega y recepción de recompensas se realizará directamente mediante el NPC correspondiente, cuando el encargo tenga una recompensa.

Los encargos relacionados con caravanas quedan pendientes para una versión posterior.

## 9. Prosperidad de la ciudad

La prosperidad es un contador global del gasto válido realizado en la economía. Incluye el gasto en comercios de la ciudad y de las caravanas.

Su única función será alcanzar umbrales que permitan atraer a dos NPC concretos de la ciudad; sus identidades y umbrales quedan pendientes. Aumentará exclusivamente mediante compras realizadas por jugadores a comerciantes permanentes de la ciudad y a caravanas. Las ventas de jugadores a NPC no aumentan la prosperidad. La contabilización de compras a caravanas requerirá una integración opcional con el mod independiente de caravanas.

## 10. Principios de diseño

La economía seguirá estos principios:

- El comercio será la principal fuente de ingresos.
- El dinero conservará su utilidad durante toda la campaña.
- Los precios base de los objetos no cambiarán según la etapa.
- Los comerciantes de ciudad tendrán catálogos fijos y especializados, con existencias y presupuestos limitados e independientes.
- Los comerciantes de ciudad compartirán un intervalo fijo de reposición completa.
- Las caravanas tendrán presupuestos variables según el tipo de grupo y podrán ofrecer mejores precios moderados, sin reposición de existencias ni presupuesto.
- Los descuentos por relación comercial dependerán de las ventas acumuladas de cada jugador con cada comerciante.
- La prosperidad global solo servirá para alcanzar umbrales que permitan atraer NPC.
- Los servicios podrán requerir dinero, materiales o ambos.
- La muerte tendrá consecuencias económicas proporcionales al dinero transportado.
- Se priorizará reutilizar mods existentes antes de desarrollar sistemas propios.
- La primera versión evitará mecanismos económicos innecesariamente complejos.

## 11. Aspectos pendientes

Los siguientes puntos todavía no tienen una definición definitiva:

- Tamaño máximo de las pilas de monedas.
- Valores base de los objetos, modificadores de compra y venta, y magnitud de las ventajas de las caravanas.
- Presupuestos de los comerciantes y cantidades iniciales de existencias.
- Intervalo compartido de reposición de los comerciantes de ciudad.
- Umbrales de ventas individuales y descuentos permanentes asociados.
- Criterios exactos para contabilizar gasto válido y umbrales de prosperidad para atraer NPC.
- Costes de los servicios.
- Coste de las parcelas adicionales.
- Recompensas y variedad definitiva de encargos.
- Integración técnica de las monedas con el mod de tumbas.
- Disponibilidad, mecánicas y recompensas del casino como contenido futuro.
- Implementación de las ventajas económicas de la profesión Comerciante y su combinación con los modificadores de los NPC.

Estos aspectos se definirán durante el desarrollo y las pruebas del modpack.


## 12. Límites de responsabilidad del mod de caravanas

Crystalfall no almacenará registros de caravanas, sus integrantes, rutas, mercancías, presupuestos, relaciones ni estados de aparición/desaparición. Cada aparición será única y temporal; cuando el mod de caravanas elimine un grupo al concluir su visita o viaje, no quedará historial comercial persistente en Crystalfall. La única información que Crystalfall necesita para su economía es el resultado de las transacciones válidas y, cuando exista integración, el importe de las compras que deban contribuir a la prosperidad global.

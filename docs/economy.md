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

### Comerciantes de ciudad

Cada comerciante tendrá:

- Una lista fija de objetos que compra.
- Una lista fija de objetos que vende.
- Precios establecidos.
- Cantidades limitadas de compra y venta.
- Reposición periódica de inventario y presupuesto.

Los objetos comprados a los jugadores se convertirán directamente en dinero. No se almacenarán para aparecer posteriormente en el inventario comercial.

El inventario de venta y el presupuesto de compra funcionarán de forma independiente.

Los comerciantes de ciudad tendrán una capacidad económica menor que las grandes caravanas.

### Presupuesto dinámico

Los comerciantes tendrán recursos económicos limitados, pero podrán recuperarlos con el tiempo.

No se busca que sus fondos se agoten permanentemente.

### Caravanas

Las caravanas tendrán preferencias comerciales según su especialidad.

Podrán:
- Comprar determinadas categorías de objetos en mayores cantidades.
- Ofrecer precios algo mejores por productos que les interesen.
- Tener mayor capacidad adquisitiva que los comerciantes habituales de la ciudad.

Las diferencias de precios serán moderadas para evitar desequilibrios.

### Precios

Cada objeto tendrá un valor base fijo durante toda la campaña.

El precio final podrá variar moderadamente según:
- El tipo de comerciante.
- La especialidad comercial.
- La profesión del jugador, especialmente Comerciante.

No se utilizará un sistema complejo de oferta y demanda ni se reducirá automáticamente el valor de los objetos conforme avance la campaña.

Los objetos y servicios más costosos aparecerán en etapas posteriores, manteniendo la utilidad del dinero durante toda la progresión.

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

Cada jugador recibirá una parcela inicial protegida dentro de la ciudad.

Si necesita más espacio, podrá comprar otra parcela libre mediante un precio fijo.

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

La actividad económica colectiva permitirá desbloquear nuevas instalaciones de la ciudad.

Se contempla utilizar el gasto acumulado de los jugadores en comercios de ciudad y caravanas como indicador de prosperidad.

Entre los desbloqueos previstos se encuentran:

- Casino.
- Gremio.

Todavía no se han definido los valores necesarios ni si ambos servicios utilizarán el mismo requisito.

## 10. Principios de diseño

La economía seguirá estos principios:

- El comercio será la principal fuente de ingresos.
- El dinero conservará su utilidad durante toda la campaña.
- Los precios base de los objetos no cambiarán según la etapa.
- Los comerciantes tendrán capacidades económicas e inventarios limitados.
- Los servicios podrán requerir dinero, materiales o ambos.
- La muerte tendrá consecuencias económicas proporcionales al dinero transportado.
- Se priorizará reutilizar mods existentes antes de desarrollar sistemas propios.
- La primera versión evitará mecanismos económicos innecesariamente complejos.

## 11. Aspectos pendientes

Los siguientes puntos todavía no tienen una definición definitiva:

- Tamaño máximo de las pilas de monedas.
- Porcentajes concretos de precios y ventajas comerciales.
- Frecuencia y cantidades de reposición de comerciantes.
- Valores de los objetos y servicios.
- Coste de las parcelas adicionales.
- Condiciones económicas para desbloquear el casino y el gremio.
- Recompensas y variedad definitiva de encargos.
- Integración técnica de las monedas con el mod de tumbas.
- Mecánicas y recompensas del casino.

Estos aspectos se definirán durante el desarrollo y las pruebas del modpack.
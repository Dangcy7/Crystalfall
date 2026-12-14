# Mod independiente de caravanas

## 1. Visión general

El sistema de caravanas se desarrollará como un mod separado de Crystalfall. Debe poder instalarse y funcionar independientemente, sin necesitar el mod Crystalfall. Este documento define el comportamiento propio de ese mod y los puntos de integración opcional con el modpack.

Las caravanas serán grupos de viajeros y comerciantes que recorrerán el mundo y visitarán ocasionalmente la ciudad.

Su función principal será ampliar las posibilidades comerciales y ofrecer objetos que no se encuentran habitualmente en los establecimientos de la ciudad.

No serán simples interfaces comerciales: estarán representadas por grupos de entidades que existirán físicamente en el mundo.

Las caravanas también podrán participar en acontecimientos, sufrir ataques y encontrarse en situaciones donde los jugadores podrán intervenir.

## 2. Aparición y visitas

Las caravanas tendrán apariciones aleatorias, sin un calendario fijo.

Podrán:

- Visitar la ciudad.
- Encontrarse durante la exploración del mundo.
- Aparecer en diferentes regiones.
- Ser encontradas en situaciones espontáneas.

No todas las caravanas tendrán que visitar la ciudad para que los jugadores puedan comerciar con ellas.

La frecuencia de aparición y la duración de sus visitas quedan pendientes de configuración.

## 3. Tipos de caravanas

Se contemplan cinco tipos iniciales.

### 3.1. Nómadas

Serán grupos grandes, similares a pequeñas aldeas ambulantes.

Características:

- Gran capacidad comercial.
- Interés por alimentos y vegetales.
- Compra de materias primas.
- Interés por algunas armas y armaduras básicas.

Representarán una oportunidad importante para vender grandes cantidades de recursos.

### 3.2. Caravana exótica

Estará especializada en productos elaborados y mercancías especiales.

Características:

- Interés por alimentos cocinados.
- Compra de tomos de encantamiento.
- Interés por pociones.
- Compra de armas poco comunes.
- Disponibilidad de productos especiales y difíciles de conseguir.

Su objetivo será ofrecer oportunidades comerciales que no se encuentran normalmente en la ciudad.

### 3.3. Comerciante ambulante

Será un grupo pequeño con mercancías variadas.

Características:

- Comercio más general.
- Variedad de productos.
- Menor capacidad adquisitiva que las caravanas grandes.

Servirá como una oportunidad comercial ocasional durante los viajes.

### 3.4. Exploradores

Serán viajeros especializados en exploración y descubrimientos.

Podrán ofrecer:

- Mapas.
- Tesoros.
- Objetos raros.
- Mercancías especiales relacionadas con sus expediciones.

Representarán una posible fuente de objetos que normalmente requieren exploración para conseguirse.

### 3.5. Militares

Serán grupos especializados en armamento y equipamiento bélico.

Características:

- Compra de armas y armaduras.
- Interés por materiales militares.
- Posibilidad de ofrecer equipamiento poco común.
- Disponibilidad de herramientas de asedio y suministros militares.

Su comercio estará orientado a jugadores interesados en el combate y la preparación para enfrentamientos importantes.

## 4. Comercio

Las caravanas tendrán preferencias comerciales según su especialidad.

Podrán comprar determinadas categorías de objetos en mayores cantidades y ofrecer precios algo mejores por los productos que les interesen.

Las diferencias de precios serán moderadas.

Cada caravana tendrá una capacidad económica propia, que podrá ser superior a la de los comerciantes habituales de la ciudad.

El sistema comercial seguirá los principios establecidos en `economy.md`:

- Los objetos tendrán valores base fijos.
- Las especialidades podrán modificar moderadamente los precios.
- El presupuesto de compra será limitado.
- No se utilizará un sistema complejo de oferta y demanda.

## 5. Presencia física y comportamiento

Las caravanas estarán representadas por grupos reales de entidades en el mundo.

No serán únicamente comerciantes estáticos.

Podrán:

- Desplazarse por el mundo.
- Permanecer temporalmente en determinados lugares.
- Defenderse ante amenazas.
- Ser atacadas por criaturas hostiles.
- Sufrir pérdidas entre sus integrantes.
- Huir o continuar su viaje después de un encuentro peligroso.

Los jugadores podrán encontrarlas durante sus expediciones e interactuar con ellas.

La posibilidad de atacar o saquear una caravana tendrá consecuencias en el mundo. El funcionamiento exacto de esas consecuencias queda pendiente.

## 6. Encuentros y acontecimientos

Las caravanas podrán participar en diferentes situaciones durante la campaña.

### Caravanas destruidas

Los jugadores podrán encontrar caravanas que hayan sido atacadas y destruidas durante sus viajes.

Estos lugares podrán contener restos y mercancías recuperables.

### Encuentros espontáneos

Los jugadores podrán encontrarse con caravanas que estén atravesando situaciones peligrosas.

Podrán decidir intervenir, ignorar el encuentro o aprovechar la situación para saquear sus mercancías.

### Participación en raids

Las caravanas que se encuentren en la ciudad durante una raid podrán participar en su defensa.

También podrán sufrir pérdidas si los enemigos consiguen alcanzarlas.

## 7. Relación con el gremio

En etapas posteriores, el gremio podrá ofrecer encargos relacionados con las caravanas.

Entre las actividades previstas se encuentran:

- Escoltar caravanas.
- Defenderlas de ataques.
- Recuperar mercancías.

Estas actividades quedan fuera del alcance inicial del sistema de encargos y se retomarán cuando se desarrollen las funciones del gremio.

Los encuentros espontáneos con caravanas podrán existir independientemente de estos encargos.

## 8. Independencia e integración con Crystalfall

El mod de caravanas administra sus propios datos y ciclo de vida: aparición, integrantes, desplazamiento, mercancías, presupuesto, condiciones comerciales, encuentros y desaparición. Crystalfall no debe controlar ni almacenar directamente estos estados.

La integración con Crystalfall será opcional. Si se incorpora, deberá limitarse a los intercambios necesarios, por ejemplo, ejecutar o comunicar transacciones comerciales válidas y notificar compras que deban contribuir a la prosperidad global. La ausencia de Crystalfall no debe impedir que el mod de caravanas funcione con su propia lógica comercial.

No se conservará una relación comercial permanente con una caravana ni un historial entre apariciones. Los encargos del gremio relacionados con caravanas también serán una integración futura, no un requisito para el funcionamiento independiente del mod.

## 9. Principios de diseño

- Las caravanas deben aportar variedad comercial.
- Sus mercancías deben ofrecer oportunidades que no existan habitualmente en la ciudad.
- Cada tipo de caravana tendrá una identidad comercial propia.
- Deben formar parte físicamente del mundo.
- Podrán sufrir consecuencias reales de los acontecimientos que ocurran durante sus viajes.
- Sus capacidades económicas serán superiores o inferiores según el tipo de grupo.
- El sistema se desarrollará como un mod independiente. Se podrán reutilizar bibliotecas o componentes compatibles cuando aporten valor, sin convertir a Crystalfall en una dependencia.

## 10. Aspectos pendientes

Los siguientes elementos todavía necesitan definición o investigación:

- Frecuencia de aparición.
- Duración de las visitas.
- Rutas y desplazamientos.
- Tamaño exacto de cada grupo.
- Inventarios y mercancías específicas.
- Presupuesto de cada tipo de caravana.
- Comportamiento ante enemigos y ataques.
- Consecuencias de atacar o saquear caravanas.
- Posible sistema de reputación entre grupos.
- Funcionamiento de los encuentros espontáneos.
- Integración con las raids de la ciudad.
- Encargos del gremio relacionados con caravanas.
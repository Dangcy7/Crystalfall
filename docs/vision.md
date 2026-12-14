# Crystalfall: The Last Bastion — Visión del proyecto

## 1. Descripción general

Crystalfall: The Last Bastion es un proyecto de modpack cooperativo de Minecraft 1.20.1 Forge, diseñado para ofrecer una experiencia RPG de aventura, exploración, progresión y supervivencia compartida.

El proyecto busca construir un mundo persistente en el que los jugadores puedan explorar regiones, descubrir estructuras, enfrentarse a jefes, desarrollar profesiones, comerciar y contribuir al crecimiento de una ciudad central.

La experiencia estará organizada alrededor de una campaña con progresión por etapas, pero conservará la libertad de un mundo abierto.

## 2. Objetivo principal

Crear una aventura cooperativa en la que cada jugador pueda desarrollar su propio camino y, al mismo tiempo, contribuir al progreso colectivo.

Los jugadores no estarán limitados a combatir. La exploración, agricultura, cocina, comercio, fabricación y otras actividades también tendrán importancia.

El mundo deberá ofrecer motivos para seguir jugando incluso después de superar los primeros desafíos.

## 3. Experiencia de juego

El modpack combinará varios elementos:

- **Exploración:** descubrir regiones, estructuras, secretos, recursos y encuentros inesperados.
- **Combate:** enfrentarse a enemigos, mazmorras y jefes con dificultad progresiva.
- **Progresión:** desbloquear materiales, objetos, regiones y nuevas posibilidades mediante hitos de campaña.
- **Profesiones:** desarrollar una especialidad que aporte ventajas y opciones particulares.
- **Economía:** conseguir y administrar dinero mediante comercio, exploración y actividades.
- **Ciudad:** construir una comunidad compartida que evolucione durante la campaña.
- **Cooperación:** permitir que los jugadores se ayuden y participen en los mismos acontecimientos.
- **Supervivencia:** mantener la importancia de los recursos, el equipamiento y la preparación.

## 4. Progresión de campaña

La aventura tendrá una progresión estructurada mediante hitos importantes.

El recorrido general contempla:

1. Un prólogo dentro de una pequeña mazmorra introductoria.
2. El descubrimiento de la ciudad central.
3. La primera gran mazmorra y el desbloqueo progresivo de materiales.
4. La exploración del Nether y la obtención de Netherite.
5. La exploración de nuevas regiones y la búsqueda de jefes y objetos especiales.
6. El acceso al End y la etapa avanzada de la campaña.
7. Un acontecimiento final relacionado con la destrucción del cristal central y una última amenaza.

Los jugadores podrán explorar lugares antes de estar preparados, aunque algunos recursos, objetos y actividades estarán restringidos por la progresión global.

Los principales desbloqueos de campaña serán compartidos por todos los jugadores.

## 5. La ciudad central

La ciudad será el punto de encuentro y desarrollo de la comunidad.

Tendrá una estructura estable desde el inicio, con murallas, plaza, calles, edificios públicos, parcelas privadas y espacios destinados a futuros habitantes.

Su función irá más allá de servir como lugar de aparición o descanso.

A medida que avance la campaña, podrán restaurarse edificios, llegar nuevos NPC y desbloquearse servicios, instalaciones y actividades.

La ciudad será segura durante la vida normal del mundo, pero podrá verse amenazada durante acontecimientos especiales, especialmente las raids.

## 6. Profesiones y especialización

Cada jugador elegirá una profesión al comenzar la aventura.

Las seis profesiones iniciales serán:

- Explorador.
- Agricultor.
- Cocinero.
- Comerciante.
- Domador.
- Artesano.

Cada profesión tendrá una identidad y una utilidad propias.

La intención es que ninguna sea indispensable para completar la campaña y que todos los jugadores puedan participar en las actividades principales, aunque algunas profesiones tengan ventajas particulares.

## 7. Economía y comercio

El comercio será una de las principales formas de obtener dinero.

Los jugadores podrán vender recursos, comprar productos, aprovechar oportunidades de caravanas y pagar servicios de la ciudad.

La economía tendrá límites y reposiciones para evitar que el dinero se consiga de manera ilimitada mediante intercambios repetitivos.

El gasto colectivo válido en los comercios de la ciudad y las caravanas contribuirá a un contador global de prosperidad. Al alcanzar determinados umbrales, la prosperidad permitirá atraer nuevos NPC a la ciudad. No desbloqueará instalaciones ni servicios directamente.

## 8. Equipamiento y combate

El equipamiento tendrá diferentes categorías de rareza, con una distinción entre armas y armaduras.

Las armas tendrán características predeterminadas y las armaduras podrán mejorar su rareza mediante reforja.

La progresión del equipamiento deberá mantener la importancia de los objetos obtenidos durante la aventura sin depender exclusivamente de reemplazarlos por versiones superiores.

Los encantamientos y accesorios permitirán complementar las características del jugador.

## 9. Acontecimientos y final de campaña

El mundo no será completamente seguro.

Las raids serán acontecimientos anunciados en los que grupos hostiles intentarán alcanzar y destruir el cristal central de la ciudad.

Si el cristal es destruido, comenzará una fase de colapso y aparecerá la amenaza final.

Los jugadores tendrán que detenerla antes de que alcance el centro.

El resultado determinará si el mundo sobrevive o si la campaña termina.

## 10. Principios de desarrollo

El desarrollo del modpack seguirá estos principios:

- **Cooperación:** las mecánicas principales deben funcionar correctamente para varios jugadores.
- **Progresión compartida:** los hitos importantes no deben obligar a cada jugador a repetir toda la campaña.
- **Libertad:** el mundo será explorable, aunque existan restricciones de progresión.
- **Especialización:** las profesiones deben aportar opciones sin monopolizar actividades.
- **Equilibrio:** las recompensas deben mantener su valor durante las distintas etapas.
- **Rendimiento:** el modpack debe funcionar en equipos modestos, evitando sistemas innecesariamente pesados.
- **Simplicidad inicial:** se priorizarán mecánicas claras y funcionales antes de añadir sistemas complejos.
- **Desarrollo gradual:** las características se implementarán, probarán y ajustarán por etapas.

## 11. Alcance del proyecto

El proyecto se desarrollará progresivamente.

El repositorio reúne el modpack y el mod propio Crystalfall. El mod propio funcionará como núcleo para coordinar las mecánicas particulares que no puedan resolverse adecuadamente mediante mods existentes, configuración o KubeJS. No pretende reemplazar todos los mods ni implementar cada sistema desde cero.

Algunos sistemas podrán desarrollarse como mods independientes. En particular, el sistema de caravanas será un mod separado, capaz de funcionar sin Crystalfall. Una integración entre ambos podrá añadirse cuando sea necesaria, pero Crystalfall no administrará directamente el estado interno de las caravanas ni dependerá de ese mod para funcionar.

No todas las ideas estarán presentes desde la primera versión. Se priorizarán los sistemas necesarios para tener una experiencia jugable y estable.

Se buscará aprovechar mods existentes cuando resuelvan correctamente una necesidad. KubeJS permitirá realizar configuraciones y personalizaciones, mientras que un mod propio podrá cubrir mecánicas específicas que requieran mayor control.

La selección definitiva de mods, las implementaciones técnicas y los valores de balance se documentarán conforme avance el desarrollo. El trabajo seguirá este orden: consolidar el diseño, investigar herramientas y compatibilidad, definir arquitectura e implementar gradualmente. Las decisiones de diseño no se limitarán anticipadamente por una herramienta concreta.

## 12. Estado del documento

Este documento representa la visión general del proyecto. Las reglas detalladas de cada sistema se encuentran en sus respectivos documentos dentro de `docs/`.

Las ideas todavía no definidas deberán tratarse como pendientes y no como características implementadas.
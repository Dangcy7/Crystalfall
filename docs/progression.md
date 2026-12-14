# Sistema de progresión

## 1. Visión general

La progresión de Modpack-2026 está diseñada para guiar a los jugadores a través de distintas etapas de desarrollo del mundo.

El avance no depende exclusivamente del combate. Los jugadores pueden progresar mediante exploración, fabricación, agricultura, cocina, comercio y otras actividades.

La campaña combina desbloqueos colectivos, niveles individuales y descubrimiento del mundo.

Los principales componentes de la progresión son:

- Nivel general del jugador.
- Progresión de materiales y equipamiento.
- Hitos y jefes.
- Exploración y descubrimiento.
- Progresión de profesiones.
- Desarrollo de la ciudad.
- Evolución de las amenazas del mundo.

## 2. Nivel general del jugador

Cada jugador dispone de un nivel general que representa su experiencia y trayectoria dentro del mundo.

### Obtención de experiencia

La experiencia puede obtenerse mediante diferentes actividades:

- Combate.
- Exploración.
- Agricultura.
- Fabricación.
- Cocina.
- Comercio.
- Domadura.
- Misiones y acontecimientos.

El sistema debe evitar que repetir acciones triviales permita subir niveles indefinidamente.

### Función del nivel

El nivel general no incrementa automáticamente las estadísticas de combate del jugador.

Su función principal es representar su progreso y establecer requisitos para determinadas actividades y objetos.

Puede utilizarse como requisito para:

- Fabricar herramientas, armas y armaduras.
- Preparar determinadas comidas.
- Crear pociones.
- Fabricar accesorios.
- Utilizar determinados objetos.
- Acceder a recetas y sistemas especiales.

### Límites de nivel

El nivel general tendrá límites temporales asociados a las etapas de la campaña.

Al alcanzar el límite de una etapa, el jugador deberá superar determinados hitos del mundo para continuar progresando.

Los valores numéricos de estos límites todavía no están definidos.

## 3. Desbloqueos globales

Los principales hitos de campaña son compartidos por todos los jugadores. La etapa global no se guardará como un contador independiente: se determinará a partir de los hitos y desbloqueos globales permanentes que ya se hayan alcanzado.

Cuando un jugador derrota por primera vez a un jefe que desbloquea un material o sistema, todos los integrantes del mundo obtienen ese desbloqueo. El hito se registra de forma permanente y no vuelve a activarse ni duplica desbloqueos si el jefe es derrotado nuevamente. Los jefes podrán repetirse y sus derrotas posteriores podrán entregar botín o experiencia normal.

No será necesario que cada jugador repita individualmente los mismos jefes. No se registrará por ahora la participación ni la cantidad de derrotas personales de cada jugador.

### Restricciones de materiales

Los materiales pueden encontrarse y almacenarse antes de desbloquearlos.

Sin embargo, mientras permanezcan bloqueados, los jugadores no podrán utilizarlos libremente.

Las restricciones pueden afectar a:

- Fabricación de objetos.
- Procesamiento de materiales.
- Cocina y recetas.
- Uso de herramientas y equipamiento.
- Otras formas de utilización de objetos.

También deben controlarse las fuentes alternativas de objetos, como cofres, enemigos, recompensas y comerciantes, para evitar saltarse la progresión.

## 4. Etapas de la campaña

La progresión general está organizada en las siguientes etapas:

### Etapa inicial: conquista de la primera mazmorra

Después del prólogo y la llegada a la ciudad, los jugadores podrán acceder a una gran mazmorra situada en la ciudad o en sus proximidades.

Esta mazmorra constituye el primer gran recorrido de progresión.

Su estructura contiene varios pisos con enemigos que se regeneran periódicamente y cuya dificultad aumenta conforme se desciende.

Los jefes principales marcan los siguientes desbloqueos:

| Hito | Desbloqueo |
|---|---|
| Primer jefe | Hierro |
| Segundo jefe | Oro |
| Tercer jefe | Diamante |
| Jefe final | Acceso al Nether |

La mazmorra permanecerá disponible después de completarla.

### Etapa del Nether

Después de desbloquear el Nether, los jugadores podrán explorar esta dimensión y acceder a una segunda mazmorra.

Esta mazmorra tendrá enemigos más peligrosos y una progresión propia.

Al final se encontrará un jefe que desbloqueará el Netherite.

El Netherite representa, por ahora, el último gran material de esta primera parte de la campaña.

### Etapa de exploración del mundo

Después de completar las dos mazmorras, la progresión dejará de depender principalmente de recorrer estructuras subterráneas.

Los jugadores alcanzarán un límite de nivel general y deberán encontrar un nuevo jefe situado en otra región del mundo.

Para localizarlo necesitarán descubrir pistas y conseguir un mapa que indique dónde continuar la expedición.

Esta etapa introduce una progresión basada en:

- Exploración de regiones desconocidas.
- Descubrimiento de estructuras.
- Mapas y pistas.
- Jefes distribuidos por el mundo.
- Nuevos niveles y desbloqueos.
- Acceso a armas y accesorios que antes no podían utilizarse.

### Etapa de búsqueda de los ojos especiales

La progresión posterior estará relacionada con la búsqueda de ojos especiales necesarios para acceder al End.

Estos objetos no serán simples recursos fabricables mediante recetas comunes.

Estarán distribuidos por diferentes lugares del mundo y podrán obtenerse mediante exploración, desafíos y enfrentamientos contra jefes.

Algunos jefes permitirán desbloquear nuevos límites de nivel general y otros proporcionarán ojos especiales.

La búsqueda de estos objetos será uno de los principales objetivos de la etapa media y avanzada.

### Etapa del End

Una vez reunidos los ojos especiales necesarios, los jugadores podrán acceder al End.

Esta dimensión representará una de las últimas grandes etapas de exploración y combate.

No se pretende ampliar indefinidamente esta parte con sistemas adicionales. El objetivo es que sirva como culminación de la progresión antes del acontecimiento final del mundo.

### Etapa final: el fin del mundo

Después del End comienza la etapa final de la campaña.

Esta etapa está relacionada con el cristal central de la ciudad, los asedios y la amenaza que intenta destruir el mundo.

Su funcionamiento se desarrolla en el documento de visión general y en el diseño de raids.

## 5. Relación entre progresión y profesiones

Las profesiones tienen su propio desarrollo mediante actividades relacionadas con su especialidad.

El nivel general del jugador también condicionará cuánto puede avanzar en su profesión.

Por tanto, aunque un jugador realice constantemente actividades relacionadas con su profesión, no podrá superar el límite general establecido por la etapa actual de la campaña.

Las profesiones no sustituyen los hitos globales ni permiten saltarse los desbloqueos de materiales.

Los detalles específicos de cada profesión se encuentran en `professions.md`.

### Incorporación de nuevos jugadores a un mundo avanzado

Un jugador que se incorpore cuando el mundo ya haya avanzado recibirá los desbloqueos globales que el mundo tenga activos, pero comenzará con nivel general 0, nivel de profesión 0, sin dinero inicial y sin equipamiento inicial. Deberá completar su propio prólogo. Después podrá utilizar equipamiento cuyo desbloqueo global ya esté disponible, siempre que cumpla los requisitos individuales del objeto. La ciudad compartida y los servicios ya desbloqueados estarán disponibles para él.

## 6. Principios de diseño

La progresión debe respetar los siguientes principios:

1. **Avance compartido:** los desbloqueos principales afectan a todos los jugadores.
2. **Exploración libre:** los jugadores pueden descubrir recursos, regiones y estructuras antes de estar preparados para superarlos.
3. **Progresión controlada:** encontrar un objeto no significa que ya pueda utilizarse.
4. **Requisitos diferenciados:** los hitos del mundo y el nivel general cumplen funciones distintas.
5. **Diversidad de actividades:** no toda la experiencia debe proceder del combate.
6. **Dificultad progresiva:** las amenazas deben evolucionar conforme avanza la campaña.
7. **Sin escalado automático de estadísticas:** el nivel general no concede directamente más daño, vida o defensa.

## 7. Aspectos pendientes de diseño

Los siguientes puntos todavía necesitan decisiones y especificaciones:

- Cantidad de experiencia necesaria por nivel.
- Límites numéricos de nivel para cada etapa.
- Experiencia concedida por cada actividad.
- Reglas contra la repetición abusiva de actividades.
- Cantidad exacta de pisos de las mazmorras.
- Identidad, mecánicas y recompensas de cada jefe.
- Requisitos exactos para desbloquear cada material.
- Sistema de mapas y pistas.
- Cantidad y localización de los ojos especiales.
- Requisitos exactos de acceso al End.
- Integración de recetas y objetos de los mods instalados.
- Relación detallada entre nivel general y nivel de profesión.

Estos aspectos se definirán durante el diseño detallado y el balance del modpack.

## 8. Registro de hitos globales

El mundo conservará los hitos permanentes necesarios para determinar sus desbloqueos y etapa global: primeras derrotas de los jefes que habilitan materiales, apertura de dimensiones y demás hitos principales de campaña, incluido el inicio del colapso. La etapa global se calcula a partir de esos hitos y no se almacena como un segundo valor independiente. El acceso al End es global: una vez que los ojos especiales activan el portal, permanece disponible para todos; no se registra un permiso individual de acceso si el propio portal ya representa ese estado.

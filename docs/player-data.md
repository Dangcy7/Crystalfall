# Datos individuales del jugador

## 1. Propósito y límites

Este documento reúne la información individual que Crystalfall necesita conservar para cada jugador. El modelo debe ser pequeño y no duplicar información que Minecraft o un mod especializado ya administra.

Los datos individuales no deben duplicar los hitos globales del mundo. Tampoco se guardarán estadísticas, historiales u objetos especiales si todavía no existe una mecánica que los necesite.

## 2. Progresión individual

Crystalfall conservará:

- Nivel general del jugador.
- Experiencia general acumulada.
- Profesión elegida.
- Nivel de la profesión.
- Experiencia de profesión.
- Indicador de prólogo completado.

El nivel general no aumenta directamente las estadísticas de combate. Sus límites dependen de la progresión global del mundo.

No se almacenará una etapa personal independiente. La etapa global se obtiene de los hitos compartidos y el progreso individual se representa mediante nivel, profesión y finalización del prólogo.

No se registrará por ahora la participación ni las derrotas personales de jefes. Los hitos de jefes relevantes son globales.

## 3. Economía individual

Las monedas son objetos físicos que permanecen en el inventario o en cofres. No se mantendrá un saldo bancario paralelo en los datos del jugador.

Para cada comerciante permanente de la ciudad se conservará el total acumulado de ventas que ese jugador ha realizado con él. Las compras no aumentan ese progreso.

La relación comercial y los descuentos permanentes se calculan a partir de ese total y de los umbrales definidos por el sistema económico. No es necesario guardar copias duplicadas de la relación o del descuento si pueden calcularse.

No se guardará relación comercial persistente ni historial con caravanas: cada aparición es temporal e independiente y el mod de caravanas administra sus propios datos.

## 4. Piedra Hogar y retorno al último origen

La Piedra Hogar siempre transporta al jugador a la ciudad. No permite seleccionar ni configurar otro destino.

Cada vez que el jugador utiliza la Piedra Hogar, Crystalfall registra y reemplaza su último origen con:

- Dimensión.
- Coordenadas X, Y y Z.

Un objeto o consumible de retorno permite regresar a ese último origen. Puede utilizarse repetidamente mientras el origen siga registrado; el registro permanece hasta que otro uso de la Piedra Hogar lo reemplaza.

Si el jugador nunca ha utilizado la Piedra Hogar y no existe un origen registrado, el objeto de retorno no funciona. Estos objetos se desbloquearán en etapas posteriores y tendrán un coste elevado; sus fuentes, funcionamiento exacto y balance quedan pendientes.

No se guarda un historial de teletransportes: solo el último origen de la Piedra Hogar.

## 5. Reaparición

Después de completar el prólogo, el punto de reaparición predeterminado del jugador será una zona designada de la ciudad.

Las camas conservan su funcionamiento vanilla y pueden establecer puntos personales. Si una cama deja de existir o su punto deja de ser válido, se aplica el comportamiento habitual de Minecraft y la ciudad funciona como punto predeterminado de respaldo.

No se duplicará en los datos de Crystalfall el punto personal que Minecraft ya administra mediante las camas.

## 6. Parcelas

El jugador conservará referencias a los identificadores de las parcelas que posee. La información canónica de cada parcela —ubicación, límites, propietario y protección— pertenece a los datos compartidos del mundo y se documenta en `world-data.md`.

La compraventa y transferencia de propiedad se administran mediante el sistema económico y el registro compartido de parcelas.

## 7. Encargos y misiones

Inicialmente, los encargos son individuales: cada jugador acepta y mantiene sus propios encargos, y el progreso y la recompensa pertenecen a ese jugador. Otros jugadores pueden ayudar a cumplir objetivos, pero el diseño inicial no permite compartir ni transferir encargos.

El progreso detallado de misiones y encargos se delegará al mod de misiones que se seleccione durante la investigación técnica. Crystalfall no duplicará ese almacenamiento. Más adelante se podrá estudiar el intercambio o la compartición de encargos si el mod elegido y su integración lo permiten.

## 8. Compañero del Domador

El sistema de compañeros queda pendiente de investigación de mods y balance. Todavía no se decide:

- La especie inicial.
- Si el compañero debe ser un perro vanilla.
- Cuántos compañeros podrá vincular el jugador.
- Si podrá cambiar de compañero.
- Si habrá entrenamiento, evolución o mejora.
- Sus habilidades y capacidades de combate o utilidad.

No se debe crear todavía un modelo de datos definitivo para el compañero. Primero se evaluarán los mods disponibles, su compatibilidad, sus interfaces de integración y el equilibrio entre daño, defensa, exploración, apoyo y utilidad.

El compañero no deberá ser indispensable para progresar ni convertir al Domador en una profesión desproporcionadamente poderosa.

## 9. Ubicación de muerte

Se conservará una sola última ubicación de muerte del jugador:

- Dimensión.
- Coordenadas X, Y y Z.

No se guardará un historial de muertes.

## 10. Datos expresamente descartados por ahora

No se conservarán los siguientes datos mientras no exista una mecánica concreta que los requiera:

- Etapa personal independiente.
- Participación o historial personal de derrotas de jefes.
- Registro de objetos especiales obtenidos.
- Lugares especiales o puntos de interés descubiertos.
- Historial general de teletransportes.
- Historial de encargos dentro de Crystalfall cuando lo administre el mod de misiones.
- Estadísticas personales adicionales.
- Tutoriales vistos.
- Configuraciones personales duplicadas.
- Saldo monetario paralelo a las monedas físicas.
- Historial de relaciones comerciales con caravanas.

Los mapas y minimapas instalados permiten a los jugadores marcar ubicaciones; no se necesita registrar cada estructura visitada.

## 11. Resumen: datos que pertenecen a otros sistemas

| Información | Responsable |
|---|---|
| Inventario y monedas físicas | Minecraft |
| Punto personal de reaparición mediante cama | Minecraft |
| Entidades, vida y posición de compañeros | Minecraft y el mod de compañeros que se seleccione |
| Encargos y progreso detallado | Mod de misiones que se seleccione |
| Protección física de parcelas | Mod de protección que se seleccione, si la integración es fiable |
| Propiedad y referencias de parcelas | Crystalfall y sus datos de jugador/mundo |

## 12. Pendientes

- Definir fuentes, coste y condiciones del objeto de retorno al último origen.
- Investigar el mod de misiones y comprobar qué datos administra y qué integración ofrece.
- Investigar mods de compañeros, domesticación y vinculación, y definir el balance del Domador.
- Definir qué datos mínimos requiere la integración con el sistema de protección de parcelas.
- Determinar si la última ubicación de muerte tendrá una función adicional o se utilizará únicamente como referencia para sistemas de recuperación.

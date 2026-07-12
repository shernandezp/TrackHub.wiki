# Viajes y Reproducción

*Revise dónde ha estado una unidad: consulte sus viajes para cualquier rango de fechas, lea las estadísticas de distancia/tiempo/velocidad, reproduzca el recorrido en el mapa y exporte la trayectoria a una hoja de cálculo.*

**Contenido**
- [Abrir la pestaña Posiciones](#abrir-la-pestaña-posiciones)
- [Consultar viajes](#consultar-viajes)
- [Fuente del historial: proveedor GPS vs TrackHub](#fuente-del-historial)
- [La lista de viajes](#la-lista-de-viajes)
- [Estadísticas del viaje](#estadísticas-del-viaje)
- [Reproducir un viaje](#reproducir-un-viaje)
- [Exportar a CSV](#exportar-a-csv)

---

## Abrir la pestaña Posiciones

Abra **Tablero** desde el menú de la izquierda y haga clic en la pestaña **Posiciones** (junto a **Unidades**). Esta pestaña es para recorridos históricos; la vista en vivo se cubre en [10-live-map-and-dashboard.md](10-live-map-and-dashboard.md).

## Consultar viajes

En la parte superior de la pestaña hay una fila de filtros:

1. **Unidad** – elija la unidad cuyo historial desea (la primera unidad queda seleccionada por usted).
2. **Fecha Inicio** y **Fecha Fin** – elija el rango de fecha y hora a revisar.
3. Haga clic en **Buscar**.

La fecha de inicio, la fecha de fin y una unidad son todos obligatorios. TrackHub carga entonces los viajes de esa unidad para el rango y los dibuja en el mapa. Si no se encuentra nada, el mapa y la lista simplemente quedan vacíos.

## Fuente del historial

Si su cuenta tiene habilitada la funcionalidad de historial de posiciones, aparece un selector **Fuente del historial** con dos opciones:

- **Proveedor GPS** – historial leído directamente del operador/proveedor GPS (la opción predeterminada).
- **TrackHub** – historial almacenado por el propio TrackHub.

Elija la fuente antes de hacer clic en **Buscar**. Si su cuenta no tiene esta funcionalidad, el selector queda oculto y TrackHub siempre usa el historial del proveedor. (El historial de posiciones es una funcionalidad de cuenta que administra su administrador; consulte [01-roles-and-permissions.md](01-roles-and-permissions.md).)

## La lista de viajes

A la derecha está la lista de viajes de su consulta, con el rango de fechas elegido mostrado en la parte superior. Cada entrada es una de:

- **En Tránsito** – la unidad estaba desplazándose. Muestra la distancia recorrida.
- **Detenido** – la unidad estaba estacionada/inactiva.

Cada entrada también muestra sus horas **Desde** y **Hasta** y su duración. Los tramos en tránsito se marcan en verde con una flecha hacia adelante; las paradas se marcan en rojo con un ícono de detención. Haga clic en cualquier entrada para seleccionar ese viaje: se resalta en el mapa y habilita la [reproducción](#reproducir-un-viaje).

## Estadísticas del viaje

Un panel **Resumen** flota sobre el mapa. Cuando no hay ningún viaje seleccionado, agrega toda la consulta; cuando selecciona un viaje, muestra solo ese viaje. Lista:

- **Distancia Total** (km)
- **Duración**
- **Vel. Máx** (km/h)
- **Vel. Prom** (km/h)
- **Paradas**
- **Alarmas**

Puede ocultar o mostrar este panel con el botón de estadísticas en el mapa.

## Reproducir un viaje

Seleccione un viaje en la lista. Si el viaje tiene una línea de tiempo, aparecen controles de reproducción debajo del mapa:

- **Reproducir / Pausar** – inicia o detiene la animación; un marcador se desplaza a lo largo de la ruta.
- **Velocidad** – elija velocidad de reproducción **1x**, **2x**, **4x** u **8x**.
- **Control deslizante de la línea de tiempo** – arrastre para saltar a cualquier punto del viaje.

## Exportar a CSV

Haga clic en el botón **Exportar** (con el ícono de descarga) en la parte superior derecha de la pestaña para guardar los viajes cargados como una hoja de cálculo CSV. El botón permanece atenuado hasta que una consulta haya devuelto viajes.

El archivo contiene una fila por cada posición registrada, con estas columnas:

| Columna | Significado |
|---|---|
| **Unidad** | El nombre de la unidad. |
| **Viaje** | El viaje al que pertenece el punto. |
| **Fecha y hora** | Cuándo se registró la posición. |
| **Latitud** | |
| **Longitud** | |
| **Velocidad (km/h)** | |

> **No hay columna de dirección.** Los puntos históricos de viaje llevan solo coordenadas y velocidad, no direcciones de calle, por lo que la exportación omite intencionalmente una columna de dirección. (Para ver la dirección de una posición en vivo, use el botón **Obtener dirección** en la ventana emergente de una unidad en el [mapa en vivo](10-live-map-and-dashboard.md#ventanas-emergentes-de-unidad).)

El archivo se nombra automáticamente a partir de la unidad, la fuente del historial y el rango de fechas, por ejemplo `replay_TRUCK-01_PROVIDER_2026-07-01_2026-07-05.csv`.

---

*Nota de rol: consultar viajes requiere acceso a posiciones/historial de posiciones. Consulte [01-roles-and-permissions.md](01-roles-and-permissions.md).*

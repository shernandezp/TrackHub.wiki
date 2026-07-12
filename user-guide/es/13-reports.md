# Reportes

*Genere un reporte de Excel sobre su flota —posiciones, actividad de geocercas, salud de la integración GPS— filtrado a las unidades y fechas que le interesan.*

**Contenido**
- [Abrir Reportes](#abrir-reportes)
- [Elegir un reporte](#elegir-un-reporte)
- [El catálogo de reportes](#el-catálogo-de-reportes)
- [Completar los filtros](#completar-los-filtros)
- [Generar el archivo de Excel](#generar-el-archivo-de-excel)
- [El límite de 100.000 filas](#el-límite-de-100000-filas)

---

## Abrir Reportes

Abra **Reportes** desde el menú de la izquierda.

## Elegir un reporte

En la parte superior hay un menú desplegable **Seleccionar Reporte**. Elija el reporte que desee; el primer reporte disponible queda seleccionado por usted. El **panel de filtros de abajo se adapta al reporte que elija** — algunos reportes necesitan una unidad y un rango de fechas, otros no necesitan nada.

La lista de reportes que puede elegir depende de su cuenta y sus permisos (consulte [01-roles-and-permissions.md](01-roles-and-permissions.md)), por lo que es posible que vea menos que el catálogo completo de abajo.

## El catálogo de reportes

Los reportes que TrackHub puede ofrecer incluyen:

**Reportes de flota / actividad**
- **Reporte de Unidades** – una instantánea de sus unidades.
- **Reporte de Posiciones** – posiciones registradas de una unidad en un rango de fechas.
- **Unidades en Geocerca** – qué unidades están dentro de geocercas.
- **Eventos de Geocerca** – actividad de entrada/salida de geocercas de una unidad en un rango de fechas.

**Reportes de integración GPS** (sobre la salud de sus conexiones y dispositivos de operadores GPS)
- **Panel de Integración GPS**
- **Estado de Operadores GPS**
- **Historial de Sincronización GPS**
- **Dispositivos GPS Sincronizados**
- **Dispositivos GPS Recién Agregados**
- **Dispositivos GPS sin Asignar**
- **Dispositivos GPS Ignorados**
- **Auditoría de Asignación de Dispositivos GPS**
- **Auditoría de Rotación de Credenciales GPS**
- **Historial de Posiciones GPS**

## Completar los filtros

El panel de filtros solo muestra los campos que un reporte realmente necesita:

- **Reporte de Posiciones** y **Eventos de Geocerca** muestran un selector de **Unidad** más los selectores de fecha y hora **Desde** y **Hasta**. Elija la unidad y el rango sobre el que desea reportar.
- **Reporte de Unidades** y **Unidades en Geocerca** no necesitan filtros — simplemente genérelos.
- Otros reportes se generan sin filtros adicionales en el panel.

Significado de los campos:
- **Unidad** – restringe el reporte a una sola unidad.
- **Desde** / **Hasta** – el inicio y el fin del período del reporte.

## Generar el archivo de Excel

Haga clic en **Generar Reporte**. TrackHub construye el reporte en el servidor y lo descarga como un archivo de Excel (`.xlsx`) nombrado según el reporte. Ábralo en Excel, Google Sheets o cualquier aplicación de hojas de cálculo.

## El límite de 100.000 filas

Los reportes están limitados a **100.000 filas** por exportación. Si sus filtros elegidos producirían más que eso (por ejemplo, un rango de fechas muy amplio en un reporte de posiciones de alto volumen), acote el rango de fechas o la selección de unidad e intente de nuevo. Elegir una ventana **Desde**/**Hasta** más ajustada es la solución habitual.

---

*Nota de rol: qué reportes aparecen, y los datos que contienen, están limitados a lo que permitan su rol y sus grupos. Consulte [01-roles-and-permissions.md](01-roles-and-permissions.md).*

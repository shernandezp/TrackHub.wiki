# Geocercas

*Dibuje zonas con nombre en el mapa —bodegas, sitios de clientes, áreas de peligro— para ver de un vistazo qué unidades están dentro de ellas.*

**Contenido**
- [Qué es una geocerca](#qué-es-una-geocerca)
- [Abrir el administrador de Geocercas](#abrir-el-administrador-de-geocercas)
- [Crear una geocerca](#crear-una-geocerca)
- [Detalle de la geocerca: nombre, tipo, color](#detalle-de-la-geocerca)
- [Editar una geocerca](#editar-una-geocerca)
- [Eliminar una geocerca](#eliminar-una-geocerca)
- [Encontrar una geocerca en la lista](#encontrar-una-geocerca-en-la-lista)
- [Cómo aparecen las geocercas en el mapa en vivo](#cómo-aparecen-las-geocercas-en-el-mapa-en-vivo)

---

## Qué es una geocerca

Una geocerca es un área que usted dibuja en el mapa y a la que le asigna un nombre, un tipo y un color. Una vez que existe una zona, TrackHub puede indicarle qué unidades están actualmente dentro de ella: el conteo **En Geocerca** del [mapa en vivo](10-live-map-and-dashboard.md#las-tarjetas-de-resumen) es exactamente eso: el número de unidades ubicadas dentro de cualquiera de sus geocercas en este momento.

## Abrir el administrador de Geocercas

Abra **Geocercas** desde el menú de la izquierda. La pantalla tiene el mapa a la izquierda y una lista de sus geocercas existentes a la derecha.

## Crear una geocerca

1. En el mapa, haga clic en el control **+** (en la parte superior del área de controles del mapa) para iniciar una nueva geocerca.
2. **Dibuje la forma** haciendo clic en puntos del mapa para trazar las esquinas del área (un polígono). Puede ajustar las esquinas mientras dibuja.
3. Cuando la forma se vea bien, haga clic en el control de **guardar (💾)** — este aparece en el mapa mientras dibuja/edita.
4. Se abre un formulario de detalle. Complételo (vea abajo) y haga clic en **Guardar**.

## Detalle de la geocerca

El formulario tiene estos campos:

- **Nombre** – obligatorio; cómo se etiqueta la zona.
- **Descripción** – texto libre opcional.
- **Tipo** – obligatorio; elija qué representa la zona. Los tipos disponibles son: Cliente, Construcción, Zona de Peligro, Estación de Combustible, Taller, Hospital, Hotel, Oficina, Parque, Parqueadero, Área Restringida, Tienda, Escuela, Bodega.
- **Color** – obligatorio; el color con el que se dibuja la zona (Rojo, Azul, Verde, Amarillo, Naranja, Púrpura, Rosado, Marrón, Negro, Blanco). Use el color para distinguir los tipos de zona de un vistazo.
- **Activa** – marque para mantener la geocerca en uso.

## Editar una geocerca

Seleccione la geocerca (desde la lista o en el mapa), luego use el control de edición del mapa para remodelarla: arrastre sus esquinas al nuevo contorno y haga clic en el control de **guardar (💾)** para confirmar la forma. El formulario de detalle se reabre para que también pueda cambiar el nombre, el tipo, el color o la descripción; haga clic en **Guardar** para finalizar.

## Eliminar una geocerca

Desde la lista de la derecha, elija la acción de eliminar para la geocerca. Aparece una confirmación **Eliminar Geocerca** — confirme para quitarla. Esto no se puede deshacer.

## Encontrar una geocerca en la lista

Use el cuadro de búsqueda para filtrar la lista de la derecha por nombre. Al seleccionar una entrada se resalta la forma correspondiente en el mapa.

## Cómo aparecen las geocercas en el mapa en vivo

Las geocercas no se muestran en el mapa en vivo hasta que active allí la **capa de geocercas** (por ejemplo, mediante el ícono de marcador de la tarjeta **En Geocerca** — consulte [10-live-map-and-dashboard.md](10-live-map-and-dashboard.md#capas-del-mapa)). Con la capa activada, cada geocerca se dibuja como una forma en el color que eligió, y la tarjeta **En Geocerca** le indica cuántas unidades están dentro de una zona en ese momento.

---

*Nota de rol: administrar geocercas requiere permisos de geocercas. Consulte [01-roles-and-permissions.md](01-roles-and-permissions.md).*

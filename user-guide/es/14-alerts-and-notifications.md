# Alertas y Notificaciones

*Sepa cuándo algo necesita atención: vea los eventos de alerta registrados, gestiónelos y configure reglas que avisen automáticamente a las personas correctas.*

**Contenido**
- [Eventos de alerta vs mensajes de error](#eventos-de-alerta-vs-mensajes-de-error)
- [Dónde ver las alertas](#dónde-ver-las-alertas)
- [Gestionar una alerta (reconocer y resolver)](#gestionar-una-alerta)
- [Leer las alertas GPS](#leer-las-alertas-gps)
- [Reglas de Notificación](#reglas-de-notificación)

---

## Eventos de alerta vs mensajes de error

Dos cosas distintas en TrackHub pueden parecer "una alerta":

- Los **Eventos de Alerta** son condiciones registradas que TrackHub conserva hasta que alguien las atiende —por ejemplo, un problema con una integración GPS—. Permanecen en una lista con un **Estado** y usted las gestiona (más abajo).
- Los **mensajes de error (toasts)** son los pequeños avisos emergentes que aparecen brevemente en una esquina cuando una acción falla (por ejemplo, cuando una pantalla no se pudo cargar). Son recordatorios momentáneos para reintentar — **no** se almacenan y no hay nada que reconocer.

El resto de esta página trata sobre los **Eventos de Alerta**.

## Dónde ver las alertas

Hay dos lugares, según lo que necesite:

**1. Administración de Cuentas → Eventos de Alerta**
Abra **Administración de Cuentas** desde el menú de la izquierda y expanda la sección **Eventos de Alerta**. Esta es la lista de trabajo donde reconoce y resuelve alertas. Columnas:

- **Tipo** – qué clase de evento es.
- **Estado** – en qué punto de su ciclo de vida está la alerta.
- **Modificado** – cuándo se actualizó por última vez.
- **Acción** – los botones para actuar sobre ella.

**2. Integración GPS → Alertas GPS Abiertas**
Abra **Integración GPS** desde el menú de la izquierda y expanda la sección **Alertas GPS Abiertas**. Esta es una vista de **solo lectura** de las alertas abiertas más recientes provenientes de la integración GPS, para que pueda revisar la salud de las conexiones sin salir de esa pantalla. Columnas:

- **Tipo de Evento**
- **Severidad** – mostrada como una insignia de color: **Crítica** (rojo), **Alta** (naranja), **Media** (azul), inferiores (gris).
- **Estado**
- **Módulo de Origen** – qué parte del sistema la generó.
- Hora de **Última Sincronización Exitosa / Visto por Última Vez**.

Para reconocer o resolver realmente una alerta, use la lista **Eventos de Alerta** en Administración de Cuentas.

## Gestionar una alerta

En **Administración de Cuentas → Eventos de Alerta**, cada alerta abierta ofrece hasta dos acciones:

- **Reconocer Alerta** – indica que la ha visto y que la está revisando. Disponible mientras la alerta sigue abierta.
- **Resolver Alerta** – la marca como atendida. Disponible hasta que la alerta se resuelva.

Una alerta que ha reconocido aún puede resolverse después. Una vez que una alerta está **resuelta**, no se ofrecen más acciones. La lista se actualiza después de cada acción.

## Leer las alertas GPS

La insignia de **Severidad** le indica de un vistazo cuán urgente es una alerta GPS — atienda primero las de nivel **Crítica** (rojo) y **Alta** (naranja). Las columnas **Módulo de Origen** y **Visto por Última Vez** le ayudan a ver dónde está el problema y si sigue ocurriendo. Si las conexiones GPS parecen incorrectas, la pantalla más amplia de **Integración GPS** muestra el estado de los operadores y el historial de sincronización para investigar más a fondo.

## Reglas de Notificación

Las reglas de notificación deciden **a quién se le avisa, y cómo, cuando ocurre un evento** — de modo que usted no tenga que vigilar la lista de alertas por su cuenta. Las encuentra en **Administración de Cuentas → Reglas de Notificación**.

Cada regla en la lista muestra su **Clave**, su **Tipo**, si está habilitada (**Estado**) y cuándo se **Modificó** por última vez, con las acciones **Editar** y **Deshabilitar**.

Para crear una, use el control de agregar (**+**) en la sección y complete el formulario **Crear Regla de Notificación**:

- **Clave** – un identificador corto para la regla (obligatorio).
- **Tipo** – la clase de regla (obligatorio).
- **Evento Disparador** – el evento que dispara la regla (obligatorio).
- **Selector de Destinatarios** – quién debe ser notificado.
- **Canales (JSON)** – cómo se les notifica (se ingresa en un formato estructurado/JSON).
- **Limitación (JSON)** – límites opcionales para que las personas no se vean saturadas con repeticiones (estructurado/JSON).
- **Configuración (JSON)** – ajustes adicionales opcionales (estructurado/JSON).
- **Habilitada** – marque para activar la regla.

Haga clic en **Guardar** para crear la regla, o en **Actualizar Regla de Notificación** al editar. Use **Deshabilitar** en una regla habilitada para desactivarla sin eliminarla.

> Las reglas de notificación son una configuración avanzada: los campos **Canales (JSON)**, **Limitación (JSON)** y **Configuración (JSON)** esperan valores estructurados (JSON), por lo que normalmente los configura un administrador. Si no está seguro de qué escribir, consulte a quien administre su cuenta.

---

*Nota de rol: los Eventos de Alerta y las Reglas de Notificación residen en Administración de Cuentas y requieren los permisos de administración correspondientes. Consulte [01-roles-and-permissions.md](01-roles-and-permissions.md).*

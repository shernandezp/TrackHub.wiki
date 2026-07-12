# Administración de Cuentas

*Propósito: todo lo que un administrador o gestor de cuenta puede configurar para su propia cuenta — usuarios, grupos, unidades, conductores, puntos de interés, documentos, notificaciones, personalización y auditoría — todo desde la página **Administración de Cuentas**.*

La página Administración de Cuentas es una única página con desplazamiento, compuesta por secciones plegables. Haga clic en el encabezado de una sección para expandirla; la mayoría de las secciones cargan sus datos la primera vez que las abre. Las secciones que permiten agregar un nuevo registro muestran un icono **+** (agregar) en el encabezado de la sección. Esta guía describe cada sección en el orden en que aparece en la página.

El acceso a esta página y a las acciones individuales depende de su rol y sus políticas — vea [01-roles-and-permissions.md](01-roles-and-permissions.md). Si falta una sección o un botón descrito aquí, probablemente no tenga el permiso correspondiente, o la funcionalidad relacionada no esté habilitada para su cuenta (vea [30-troubleshooting.md](30-troubleshooting.md)).

## Contenido

- [Cuenta](#cuenta)
- [Personalización](#personalización)
- [Dispositivos](#dispositivos)
- [Unidades (transportadores)](#unidades-transportadores)
- [Asignar un dispositivo a una unidad](#asignar-un-dispositivo-a-una-unidad)
- [Usuarios](#usuarios)
- [Roles](#roles)
- [Políticas](#políticas)
- [Grupos](#grupos)
- [Puntos de Interés](#puntos-de-interés)
- [Funcionalidades de Cuenta](#funcionalidades-de-cuenta)
- [Conductores](#conductores)
- [Auditoría](#auditoría)
- [Reglas de Notificación](#reglas-de-notificación)
- [Eventos de Alerta](#eventos-de-alerta)
- [Enlaces Públicos](#enlaces-públicos)
- [Documentos](#documentos)
- [Procesos en Segundo Plano](#procesos-en-segundo-plano)

---

## Cuenta

Muestra los datos principales de su cuenta.

- Columnas: **Nombre**, **Descripción**, **Tipo**, **Modificado**, y una acción **Editar**.
- Haga clic en **Editar** para abrir el diálogo **Detalle de la Cuenta**, cambiar el **Nombre** (obligatorio) o la **Descripción**, y presione **Guardar**.

El tipo, el estado y la creación de la cuenta son gestionados por el equipo de plataforma en Administración del Sistema — vea [21-system-administration.md](21-system-administration.md).

## Personalización

Personalice cómo se ve su cuenta en el portal y en las exportaciones.

Campos:

- **Nombre para Mostrar** (obligatorio) — el nombre que se muestra para su cuenta.
- **Documento del Logo** — el identificador del documento de logo que se usará.
- **Color Primario** (obligatorio) — un color hexadecimal como `#1A73E8`. Un pequeño recuadro de color junto al campo muestra una **Vista Previa** en vivo; el valor debe ser un color hexadecimal válido de 6 dígitos o el guardado será rechazado.
- **Encabezado de Reporte / Exportación** — texto colocado en la parte superior de los reportes y exportaciones generados.

Presione **Guardar** para aplicar. Algunos cambios pueden aparecer solo después de actualizar la página.

## Dispositivos

Lista los dispositivos de rastreo sin procesar conocidos por su cuenta.

- Columnas: **Nombre** (con el ID del dispositivo), **Número de Serie**, **Descripción**, **Tipo**, y una acción.
- La única acción es **Eliminar**. Al eliminar se le pide confirmar ("¿Está seguro de que desea eliminar este dispositivo?").
- Aquí no hay un botón de "agregar dispositivo" — los dispositivos normalmente aparecen de forma automática cuando se sincronizan desde su proveedor GPS (vea [22-gps-integration.md](22-gps-integration.md)).

## Unidades (transportadores)

Una **Unidad** es un vehículo, activo, persona o cosa rastreada (la aplicación las llama "Unidades"; algunas pantallas se refieren a ellas como transportadores). Esta sección le permite crearlas y administrarlas.

- Las columnas incluyen el **Nombre** de la unidad, el **Tipo**, y acciones de editar/eliminar.
- Haga clic en el icono **+** para agregar una unidad. El diálogo **Detalle de la Unidad** solicita:
  - **Nombre** (obligatorio)
  - **Tipo** (obligatorio) — elegido de la lista de tipos de unidad (automóvil, camión, motocicleta, activo, etc.)
- Presione **Guardar**.
- Use **Editar** para cambiar una unidad, o **Eliminar** para quitarla (se le pide confirmar).

## Asignar un dispositivo a una unidad

La vinculación de un dispositivo GPS a una unidad se realiza en la página **Integración GPS**, en la sección **Asignaciones de Dispositivos** (vea [22-gps-integration.md](22-gps-integration.md)). Se describe aquí porque conecta sus dispositivos con sus unidades.

Para asignar un dispositivo:

1. Abra **Asignaciones de Dispositivos**.
2. Elija la **Unidad que recibirá el dispositivo** y un **Dispositivo GPS sin asignar** (solo se listan los dispositivos que aún no están asignados a una unidad).
3. Presione **Asignar Dispositivo**.

La tabla de asignaciones muestra, para cada vínculo:

- **Principal** — Sí/No. El dispositivo principal es la fuente principal de datos de posición para esa unidad. Cuando asigna un dispositivo desde el portal, se crea como el dispositivo principal.
- **Prioridad** — un número usado para ordenar múltiples dispositivos en la misma unidad (los números más bajos se consideran primero). Las asignaciones creadas desde el portal usan prioridad 0.
- **Estado** — **Activa** (en efecto), **Finalizada** (detenida), o **Reemplazada** (sustituida por una asignación más nueva).
- **Vigente Desde** / **Vigente Hasta** — la ventana de tiempo en que la asignación es válida.

**Finalizar una asignación:** para una asignación **Activa**, presione **Finalizar Asignación**. Se le solicita un motivo y luego el vínculo se cierra (su estado pasa a **Finalizada**) y el dispositivo vuelve a estar disponible para asignar. Use **Mostrar Todo** / **Solo Activas** para incluir u ocultar las asignaciones finalizadas.

## Usuarios

Administre las personas que pueden iniciar sesión en su cuenta.

- Columnas: **Nombre de Usuario** (con el correo electrónico), **Primer Nombre**, **Apellido**, **Estado**, una columna **Acción**, y una columna **Contraseña**.
- Haga clic en el icono **+** para agregar un usuario. El diálogo **Detalle del Usuario** recopila:
  - **Correo Electrónico** (obligatorio)
  - **Contraseña** (obligatoria, se muestra solo al crear un nuevo usuario)
  - **Nombre de Usuario**
  - **Primer Nombre** (obligatorio), **Segundo Nombre**, **Apellido** (obligatorio), **Segundo Apellido**
  - **Fecha de Nacimiento**
  - Casillas **Activo** y **Usuario de Integración**
- Presione **Guardar**.

Acciones de fila:

- **Editar** — reabre el diálogo Detalle del Usuario para cambiar los datos de la persona (el campo de contraseña se oculta al editar).
- **Eliminar** — quita al usuario (se le pide confirmar).
- **Contraseña** (en la columna Contraseña) — abre el diálogo **Actualizar Contraseña**; escriba una nueva contraseña y presione **Guardar**.
- **Desbloquear** — aparece en la columna **Estado** solo cuando un usuario está actualmente bloqueado (por ejemplo, tras demasiados intentos fallidos de inicio de sesión). Haga clic para desbloquear la cuenta de inmediato. Los usuarios que no están bloqueados muestran **Activo**.

Las contraseñas deben contener al menos **8 caracteres**, incluyendo **una letra mayúscula**, **una letra minúscula** y **un número**.

Los roles y políticas que tiene un usuario se asignan en las secciones **Roles** y **Políticas** más abajo.

## Roles

Los roles agrupan permisos (por ejemplo, Gestor, Usuario, Administrador). Use esta sección para controlar qué usuarios tienen cada rol.

- La sección lista los roles disponibles en su cuenta.
- Al seleccionar un rol se abre el diálogo **Asignar Rol**, que muestra los usuarios actualmente asignados a ese rol. Dentro del diálogo:
  - Elija un usuario de la lista desplegable y agréguelo al rol.
  - Seleccione uno o más usuarios listados y quítelos del rol.
  - Cierre el diálogo cuando termine.

Para conocer lo que puede hacer cada rol, vea [01-roles-and-permissions.md](01-roles-and-permissions.md).

## Políticas

Las políticas son conjuntos de permisos detallados (como Acceso Total, Administrar Usuarios, Solo Lectura, Actualización Limitada, Auditoría). Esta sección controla qué usuarios tienen cada política.

- La sección lista las políticas disponibles en su cuenta.
- Al seleccionar una política se abre el diálogo **Asignar Política**, que funciona como el diálogo de roles: agregue un usuario de la lista desplegable, o seleccione usuarios listados y quítelos, luego cierre.

Vea [01-roles-and-permissions.md](01-roles-and-permissions.md) para saber cómo se combinan los roles y las políticas.

## Grupos

Los grupos le permiten organizar unidades y usuarios juntos (por ejemplo, por sucursal o región).

- Las columnas incluyen el **Nombre** del grupo, la **Descripción**, y acciones.
- Haga clic en el icono **+** para agregar un grupo. El diálogo **Detalle del Grupo** solicita **Nombre** y **Descripción** (ambos obligatorios); presione **Guardar**.
- Acciones de fila:
  - **Editar** el nombre/descripción del grupo.
  - **Eliminar** el grupo (confirme cuando se le pida).
  - **Asignar Unidad** — abre el asignador de unidades: agregue unidades al grupo desde la lista desplegable, o seleccione unidades listadas y quítelas.
  - **Asignar Usuario** — abre el asignador de usuarios: agregue usuarios al grupo desde la lista desplegable, o seleccione usuarios listados y quítelos.

## Puntos de Interés

Los Puntos de Interés (POI) son ubicaciones con nombre que puede mostrar en el mapa, como sitios de clientes, bodegas, estaciones de combustible o talleres.

- Columnas: **Nombre**, **Tipo**, **Coordenadas**, **Grupo**, **Activo**, y acciones de editar/eliminar.
- Haga clic en el icono **+** para agregar un POI. El diálogo **Detalle del Punto de Interés** recopila:
  - **Nombre** (obligatorio)
  - **Descripción**
  - **Tipo** (obligatorio) — Sitio de Cliente, Bodega, Estación de Combustible, Peaje, Área de Descanso, Taller, Puerto u Otro
  - **Latitud** (obligatoria) — un número entre -90 y 90
  - **Longitud** (obligatoria) — un número entre -180 y 180
  - **Dirección**
  - **Color** y **Grupo** (opcionales)
  - Casilla **Activo**
- Presione **Guardar**. Usted mismo ingresa las coordenadas y la dirección; el diálogo valida que la latitud y la longitud estén dentro del rango.
- Use **Editar** o **Eliminar** en cualquier fila (la eliminación le pide confirmar).

## Funcionalidades de Cuenta

Una lista de solo lectura de las funcionalidades opcionales aprovisionadas para su cuenta (como integración GPS, historial de posiciones, geocercado, gestión de viajes, aplicación móvil para conductores, enlaces públicos, documentos y notificaciones).

- Columnas: **Funcionalidad**, **Habilitada** (Sí/No), **Nivel**, **Origen**, y **Modificado**.
- Los gestores solo pueden ver esta lista. Activar o desactivar funcionalidades es una decisión de suscripción gestionada por el equipo de plataforma en Administración del Sistema (vea [21-system-administration.md](21-system-administration.md)).

## Conductores

Administre los conductores asociados con sus unidades.

- Las columnas incluyen los datos del conductor y acciones.
- Haga clic en el icono **+** para agregar un conductor. El diálogo **Crear Conductor** recopila:
  - **Nombre** (obligatorio)
  - **Teléfono**
  - **Tipo de Documento** y **Número de Documento**
  - **Código de Empleado**
  - **Número de Licencia** y **Vencimiento de Licencia** (fecha)
  - **Transportador Predeterminado** (la unidad que este conductor suele operar)
  - Casilla **Activo**
- Presione **Guardar**. Al editar un conductor existente se abre el mismo diálogo titulado **Actualizar Conductor**.

## Auditoría

Un registro de solo lectura de las acciones relevantes para la seguridad realizadas en su cuenta, para que pueda ver quién hizo qué.

- Columnas: **Acción**, **Actor** (quién la realizó), **Recurso** (qué se vio afectado), **Resultado** (por ejemplo, éxito o fallo), y **Ocurrió En**.
- La lista es solo para revisión; no hay acciones que realizar aquí.

## Reglas de Notificación

Defina reglas que envían notificaciones cuando ocurren eventos específicos.

- Columnas: **Clave**, **Tipo**, **Estado** (habilitada Sí/No), **Modificado**, y acciones.
- Haga clic en el icono **+** para agregar una regla. El diálogo **Crear Regla de Notificación** recopila una **Clave**, un **Tipo**, un **Evento Disparador**, y opciones opcionales de destinatario/canal/limitación/configuración, además de un indicador **Habilitada**; presione **Crear Regla**.
- Acciones de fila:
  - **Editar** una regla existente (**Actualizar Regla de Notificación**).
  - **Deshabilitar** una regla habilitada.

Para una visión más amplia de alertas y notificaciones, vea [14-alerts-and-notifications.md](14-alerts-and-notifications.md).

## Eventos de Alerta

Muestra las alertas generadas para su cuenta y le permite gestionarlas.

- Columnas: **Tipo**, **Estado**, **Modificado**, y acciones.
- Acciones de fila:
  - **Reconocer Alerta** — marca una alerta abierta como vista (disponible hasta que se reconozca o resuelva).
  - **Resolver Alerta** — marca la alerta como resuelta (disponible hasta que se resuelva).

## Enlaces Públicos

Los enlaces públicos (tokens de acceso compartido) le permiten otorgar acceso limitado y con tiempo definido a un recurso específico sin necesidad de iniciar sesión.

- Columnas: **Recurso**, **Ámbitos**, **Vence En**, **Accesos**, **Estado**, y una acción.
- El icono **+** (crear) aparece solo cuando la funcionalidad de enlaces públicos está habilitada para su cuenta. El diálogo **Crear Enlace Público** recopila:
  - **Tipo de Recurso** (obligatorio)
  - **Id del Recurso** (obligatorio)
  - **Ámbitos (separados por coma)** (obligatorio)
  - **Propósito**
  - **Vence En** (obligatorio)
- Después de crear un enlace, el portal muestra el **Token de Enlace Público** una sola vez. Cópielo de inmediato — la advertencia "Copie este token ahora. No se mostrará de nuevo." significa que no podrá recuperarse más tarde.
- **Accesos** muestra cuántas veces se ha usado el enlace.
- **Revocar Enlace Público** deshabilita de inmediato un enlace activo. Una vez revocado, un enlace muestra un estado revocado y no puede volver a usarse. Puede listar y revocar enlaces existentes incluso cuando la creación de nuevos enlaces no está habilitada.

## Documentos

Almacene y administre documentos. Esta sección tiene tres subsecciones, cada una un panel plegable.

**Biblioteca de Documentos** — busque entre los documentos de su cuenta.

- Filtre por **Tipo** (categoría) y/o **Estado**, luego presione el botón de búsqueda.
- Columnas: **Nombre de Archivo** (o título), **Propietario**, **Tipo**, **Clasificación**, **Estado**, **Estado de Análisis**, y una acción **Descargar** cuando el documento está disponible.

**Documentos por Vencer** — un panel de documentos próximos a vencer.

- Columnas: **Tipo**, **Propietario**, **Vence En**, **Estado**.

**Tipos de Documento** — configure las categorías que usa su cuenta (botón de agregar visible cuando la funcionalidad de documentos está habilitada).

- Columnas: **Tipo**, **Obligatorio**, **Controla Vencimiento**, **Validez Predeterminada (días)**, **Estado**, y una acción.
- El icono **+** abre el diálogo de tipo: defina un **Tipo** (categoría, obligatorio), un **Título** para mostrar, una **Validez Predeterminada (días)**, y los indicadores **Obligatorio** y **Controla Vencimiento**. Presione **Guardar**.
- La acción de bloqueo en una fila deshabilita ese tipo.

**Subida, versiones y compartir.** Los documentos normalmente se suben desde el panel de detalle del elemento al que pertenecen (por ejemplo, una unidad o un conductor), usando un panel de documentos incorporado que ofrece:

- **Subir Documento** — arrastre un archivo al área de soltar ("Arrastre y suelte un archivo aquí, o haga clic para seleccionar") o haga clic para explorar, luego elija un **Tipo** (categoría), una **Clasificación** (Público, Interno, Confidencial o Legal), un **Título** opcional, y una fecha de vencimiento opcional. Presione **Guardar**.
- **Nueva Versión** — suba un archivo de reemplazo para un documento existente; puede agregar un **Motivo**. La columna **Versión** lleva el número de versión actual.
- **Descargar** — descarga el archivo actual.
- **Compartir** — crea un enlace público para compartir el documento. Defina un **Propósito** y un **Vence En**, luego presione **Guardar**; la URL de compartir se muestra una sola vez con la advertencia "Copie este enlace ahora. El token no se mostrará de nuevo."
- **Anular** — marca un documento como anulado.
- **Quitar Referencia** — quita el documento de ese propietario.

**Qué significa el Estado de Análisis.** Cada documento subido se analiza en busca de virus. El estado le indica si es seguro usarlo:

- **Limpio** — el archivo pasó el análisis y puede descargarse.
- **En Cuarentena** — "Analizando — disponible cuando esté limpio". El archivo aún se está verificando y todavía no se puede descargar.
- **Infectado** o **Fallido** — "Bloqueado: análisis de virus fallido". El archivo no pasó el análisis y está bloqueado para descarga.

## Procesos en Segundo Plano

Una vista de solo lectura de los procesos automatizados que se ejecutan para su cuenta (por ejemplo, mantenimiento programado, verificaciones de vencimiento o tareas de sincronización).

- Columnas: **Proceso**, **Estado**, **Intentos**, **Inicio**.
- Esto es solo para visibilidad; no hay acciones. Si un proceso falla repetidamente, contacte a su administrador.

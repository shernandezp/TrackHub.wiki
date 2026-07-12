# Administración del Sistema

*Propósito: los controles a nivel de toda la plataforma que usan los superadministradores para crear y administrar cuentas, sus gestores, clientes de integración, datos de referencia compartidos, funcionalidades por cuenta y accesos de soporte.*

La página **Administrador del Sistema** es una única página con desplazamiento compuesta por secciones plegables, similar a Administración de Cuentas pero operando sobre toda la plataforma en lugar de una sola cuenta. Haga clic en un encabezado para expandir una sección; las secciones que crean nuevos registros muestran un icono **+** (agregar).

Esta página está restringida a los superadministradores de la plataforma — vea [01-roles-and-permissions.md](01-roles-and-permissions.md). Las secciones se describen en el orden en que aparecen.

## Contenido

- [Cuentas](#cuentas)
- [Crear un gestor de cuenta](#crear-un-gestor-de-cuenta)
- [Cambiar el estado de una cuenta](#cambiar-el-estado-de-una-cuenta)
- [Clientes API](#clientes-api)
- [Permisos de Cliente de Servicio](#permisos-de-cliente-de-servicio)
- [Tipos de Unidades](#tipos-de-unidades)
- [Proveedores de Geocodificación](#proveedores-de-geocodificación)
- [Funcionalidades de Cuenta](#funcionalidades-de-cuenta)
- [Concesiones de Soporte](#concesiones-de-soporte)

---

## Cuentas

La lista maestra de todas las cuentas (inquilinos) de la plataforma.

- Columnas: **Nombre**, **Descripción**, **Tipo**, **Estado**, **Modificado**, una acción **Editar**, una acción **Cambiar Estado**, y una acción **Agregar** (usuario).
- Haga clic en el icono **+** para crear una nueva cuenta. El diálogo **Detalle de la Cuenta** recopila:
  - **Nombre** (obligatorio)
  - **Descripción**
  - El primer usuario de la cuenta: **Correo Electrónico** (obligatorio), **Contraseña** (obligatoria), **Primer Nombre** (obligatorio), **Apellido** (obligatorio)
  - **Tipo** (obligatorio)
  - Casilla **Activo**
- Presione **Guardar**. Crear una cuenta también crea su usuario administrador inicial a partir de los campos anteriores.
- Use **Editar** en una fila para cambiar el nombre, la descripción, el tipo o el indicador de activo de una cuenta existente.

### Crear un gestor de cuenta

Cada fila de cuenta tiene una acción **Agregar** en la columna **Agregar Usuario**. Haga clic en ella para abrir el diálogo de usuario ya vinculado a esa cuenta, luego complete los datos del gestor (correo electrónico, contraseña, nombre, etc.) y presione **Guardar**. Esto agrega un usuario de nivel gestor a esa cuenta específica sin salir de Administración del Sistema.

### Cambiar el estado de una cuenta

Las cuentas pasan por un ciclo de vida. El estado actual se muestra como una insignia de color en la columna **Estado**:

- **Prueba** — una cuenta nueva en periodo de prueba.
- **Activa** — una cuenta totalmente operativa.
- **Suspendida** — bloqueada temporalmente (los usuarios ven una pantalla de "cuenta no operativa").
- **Cancelada** — cerrada.
- **Archivada** — retirada y de solo lectura.

Haga clic en **Cambiar Estado** en una fila para abrir el diálogo **Cambiar Estado**. La lista desplegable **Nuevo Estado** solo ofrece las transiciones permitidas desde el estado actual:

- Desde **Prueba** → Activa, Suspendida o Cancelada
- Desde **Activa** → Suspendida o Cancelada
- Desde **Suspendida** → Activa (reactivar), Cancelada o Archivada
- Desde **Cancelada** → Activa o Archivada
- **Archivada** es final — no se ofrecen más cambios, por lo que la acción Cambiar Estado no aparece.

Ingrese un **Motivo** y presione **Guardar**. El motivo es **obligatorio** al mover una cuenta a **Suspendida** o **Cancelada**; para otras transiciones es opcional. Suspender o cancelar una cuenta detiene de inmediato el uso de la aplicación por parte de sus usuarios (ven la pantalla "Cuenta No Disponible" — vea [30-troubleshooting.md](30-troubleshooting.md)).

## Clientes API

Los clientes de integración permiten que sistemas externos se conecten a la plataforma, opcionalmente actuando como un usuario vinculado.

- Las columnas incluyen **Nombre**, y un **Usuario Vinculado**, además de acciones de editar/eliminar.
- Haga clic en el icono **+** para agregar un cliente. El diálogo **Detalle del Cliente API** recopila (para un nuevo cliente):
  - **Nombre** (obligatorio)
  - **Descripción**
  - **Clave Secreta** (obligatoria) — la credencial del cliente
  - **Usuario Vinculado** — opcionalmente vincule el cliente a un usuario existente (un "usuario de integración")
- Presione **Guardar**. Al editar un cliente existente, solo se puede cambiar la selección de usuario vinculado; el nombre, la descripción y la clave secreta se definen al crearlo.
- **Eliminar** quita un cliente después de que usted confirme ("¿Está seguro de que desea eliminar este cliente?").

Los usuarios de integración son usuarios comunes marcados como cuentas de integración (creados en Administración de Cuentas → Usuarios, o aquí mediante el campo de usuario vinculado). Permiten que un cliente actúe en nombre de una identidad de máquina en lugar de una persona.

## Permisos de Cliente de Servicio

Reglas detalladas que indican qué cliente puede realizar qué acción sobre qué recurso, opcionalmente acotadas a una cuenta.

- Columnas: **Cliente**, **Cuenta** (o **Todas las cuentas**), **Recurso**, **Acción**, **Ámbito**, **Audiencia**, **Activo**, **Ventana de Vigencia**, y acciones de editar/eliminar.
- Haga clic en el icono **+** para agregar un permiso. El diálogo recopila **Cliente**, una **Cuenta** opcional (déjela en blanco para todas las cuentas), **Recurso**, **Acción**, **Ámbito**, **Audiencia**, un indicador **Activo**, y una ventana opcional **Vigente Desde** / **Vigente Hasta** (campos obligatorios: cliente, recurso, acción, ámbito, audiencia).
- Use **Editar** para cambiar una regla o el icono de eliminar para quitarla (se le pide confirmar).

## Tipos de Unidades

Defina las categorías de unidades rastreadas y los umbrales de movimiento usados para interpretar sus datos.

- Haga clic en el icono **+** para agregar un tipo. El diálogo **Detalle del Tipo de Unidad** recopila:
  - **Detenido (Minutos)** (obligatorio) — cuánto tiempo sin movimiento cuenta como detenido
  - **Tiempo Máximo (Minutos)** (obligatorio)
  - **Máxima Distancia (Km)** (obligatoria)
  - Casilla **Basado en Ignición** — si el estado detenido/en movimiento se determina a partir de la señal de ignición (ACC)
- Presione **Guardar**.

## Proveedores de Geocodificación

Configure los servicios usados para convertir coordenadas en direcciones de calle. Solo un proveedor está activo a la vez.

- Columnas: **Nombre**, **Tipo**, **URI del Endpoint**, **Solicitudes por Segundo**, **Activo**, y acciones.
- Haga clic en el icono **+** para agregar un proveedor. El diálogo **Detalle del Proveedor de Geocodificación** recopila:
  - **Nombre** (obligatorio)
  - **Tipo** (obligatorio) — **Nominatim**, **OpenRouteService** o **Google**
  - **URI del Endpoint** (obligatoria)
  - **Clave API**
  - **Solicitudes por Segundo** (predeterminado 1) y **Tiempo de Espera (Segundos)** (predeterminado 5)
  - **Configuración (JSON)** — opciones avanzadas opcionales
- Presione **Guardar**.
- Acciones de fila:
  - **Editar** el proveedor.
  - **Eliminar**lo (confirme cuando se le pida).
  - **Activar** — se muestra solo en los proveedores que no están actualmente activos. Activar un proveedor lo convierte en el usado para las búsquedas de direcciones (y desactiva el anterior).

## Funcionalidades de Cuenta

Active o desactive funcionalidades opcionales por cuenta y defina su nivel de suscripción y su configuración de almacenamiento. Este es el control maestro que los gestores solo pueden ver en su propia página de Administración de Cuentas.

- La lista está agrupada por cuenta y muestra, para cada funcionalidad, la **Cuenta**, la **Funcionalidad**, **Habilitada** (Sí/No), el **Nivel**, y el **Origen**, con una acción **Editar**.
- Haga clic en el icono **+** para agregar una funcionalidad a una cuenta (**Agregar Funcionalidad a la Cuenta**): elija la **Cuenta** y la **Funcionalidad**, luego defina las opciones a continuación.
- Editar una fila existente fija la cuenta y la funcionalidad y le permite cambiar:
  - **Habilitada** — el interruptor de encendido/apagado de esa funcionalidad en esa cuenta.
  - **Nivel** — el nivel de suscripción (predeterminado `default`).
  - Un valor de almacenamiento/costo para ciertas funcionalidades: **Intervalo de Almacenamiento (Segundos)** para integración GPS, o **Días de Retención** para el historial de posiciones.
- Presione **Guardar**.

Las funcionalidades que se pueden administrar incluyen integración GPS, historial de posiciones GPS, geocercado, gestión de viajes, aplicación móvil para conductores, enlaces públicos, documentos y notificaciones. Cuando una funcionalidad está deshabilitada para una cuenta, sus usuarios no ven los elementos de menú relacionados y reciben un mensaje de "funcionalidad no habilitada" si intentan usarla (vea [30-troubleshooting.md](30-troubleshooting.md)).

## Concesiones de Soporte

Concesiones con tiempo definido que permiten a un usuario de soporte acceder a una cuenta específica para resolver problemas, con un motivo y una referencia de ticket para dejar constancia.

- Columnas: **Cuenta**, **Id de Usuario de Soporte**, **Razón**, **Referencia del Ticket**, **Nivel de Acceso**, la ventana de inicio/fin, **Estado**, y acciones.
- Haga clic en el icono **+** para solicitar una concesión (**Solicitud de Acceso de Soporte**). El diálogo recopila:
  - **Cuenta** (obligatoria) e **Id de Usuario de Soporte** (obligatorio)
  - **Razón** (obligatoria) y **Referencia del Ticket** (obligatoria)
  - **Nivel de Acceso** (predeterminado `read`)
  - **Inicia** (obligatorio) y **Finaliza** (obligatorio)
- Presione **Guardar**.
- Acciones de fila:
  - **Aprobar Acceso de Soporte** — aprueba una solicitud pendiente; el estado pasa a aprobado. Disponible hasta que la concesión se apruebe o se revoque.
  - **Revocar Acceso de Soporte** — cancela la concesión de inmediato. Disponible hasta que se revoque.

Una concesión de soporte es lo que permite a un usuario de soporte de la plataforma ver y trabajar temporalmente dentro de otra cuenta — está acotada por el nivel de acceso y solo es válida durante la ventana de tiempo y el ticket que usted registre, y cada concesión queda visible aquí para su revisión.

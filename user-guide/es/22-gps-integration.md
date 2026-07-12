# Integración GPS

*Propósito: conecte su cuenta con sus proveedores de rastreo GPS, mantenga la lista de dispositivos sincronizada, vigile la salud de la integración y comprenda qué significa cada estado.*

La página **Integración GPS** reúne todo lo relacionado con el vínculo entre TrackHub y su(s) proveedor(es) GPS. En la parte superior hay un panel de salud; debajo se encuentran secciones plegables para operadores, historial de sincronización, alertas, dispositivos, asignaciones y retención. Haga clic en un encabezado para expandir una sección; la sección de operadores tiene un icono **+** (agregar).

El acceso depende de su rol y de que la funcionalidad de integración GPS esté habilitada para su cuenta — vea [01-roles-and-permissions.md](01-roles-and-permissions.md) y [30-troubleshooting.md](30-troubleshooting.md).

## Contenido

- [Qué es un operador](#qué-es-un-operador)
- [Crear un operador](#crear-un-operador)
- [Credenciales y prueba de conectividad](#credenciales-y-prueba-de-conectividad)
- [Habilitar y deshabilitar un operador](#habilitar-y-deshabilitar-un-operador)
- [Activar una sincronización de dispositivos](#activar-una-sincronización-de-dispositivos)
- [El panel de integración](#el-panel-de-integración)
- [Sincronizaciones Recientes](#sincronizaciones-recientes)
- [Alertas GPS Abiertas](#alertas-gps-abiertas)
- [Dispositivos Sincronizados](#dispositivos-sincronizados)
- [Asignaciones de Dispositivos](#asignaciones-de-dispositivos)
- [Retención de Posiciones](#retención-de-posiciones)

---

## Qué es un operador

Un **operador** es una conexión configurada a un proveedor GPS — la cuenta, el servidor y las credenciales que TrackHub usa para extraer dispositivos y posiciones de una plataforma de rastreo. Cada operador habla un **protocolo** (el tipo de integración del proveedor). Los protocolos admitidos son:

- **COMMAND_TRACK**
- **TRACCAR**
- **GEOTAB**
- **GPS_GATE**

Puede tener varios operadores (por ejemplo, uno por proveedor o por cuenta de proveedor).

## Crear un operador

En la sección **Operadores GPS**, haga clic en el icono **+**. El diálogo **Detalle del Operador** recopila:

- **Nombre** (obligatorio)
- **Descripción**
- **Número de Teléfono**, **Correo Electrónico**, **Dirección**, **Nombre de Contacto**
- **Intervalo de Sincronización (min)** — con qué frecuencia se sincroniza el operador automáticamente (predeterminado 30)
- **Protocolo** (obligatorio) — uno de los protocolos listados arriba

Presione **Guardar**. El nuevo operador aparece en la lista mostrando su protocolo, intervalo de sincronización, estado de habilitación, salud, última sincronización exitosa y última fecha de modificación.

## Credenciales y prueba de conectividad

Cada operador necesita credenciales antes de poder conectarse. En la fila del operador, haga clic en **Credencial** (la acción de llave). El diálogo **Credencial** recopila:

- **URL** (obligatoria) — el endpoint del proveedor
- **Nombre de Usuario**
- **Contraseña**
- **Clave Secreta** y **Clave Secreta 2** (usadas por los proveedores que se autentican con claves)

Complete los campos que su proveedor requiera y presione **Guardar**.

Para verificar la conexión, haga clic en la acción **Probar Credencial** (la marca de verificación) en la fila del operador. Un diálogo informa el resultado:

- **La credencial fue probada con éxito** — TrackHub alcanzó al proveedor con las credenciales almacenadas.
- **Ocurrió un error al probar la credencial** — la conexión falló. Esto suele significar que la URL es incorrecta, que el usuario/contraseña/claves son incorrectos o han expirado, o que el proveedor no es accesible. Reabra el diálogo **Credencial**, corrija los datos y vuelva a probar.

## Habilitar y deshabilitar un operador

Cada operador tiene una acción **Habilitar** / **Deshabilitar** (la acción de encendido) en su fila. Deshabilitar un operador impide que se sincronice automáticamente y marca su salud como **Deshabilitado**; sus dispositivos dejan de recibir nuevas posiciones. Habilitarlo reanuda la operación normal. Use deshabilitar cuando desee pausar un proveedor sin eliminar su configuración.

También puede **Editar** los datos de un operador, o **Eliminar**lo (se le pide confirmar).

## Activar una sincronización de dispositivos

Una sincronización extrae la lista de dispositivos actual (y las posiciones recientes) del proveedor bajo demanda, en lugar de esperar al intervalo automático.

- **Sincronizar** (la acción de sincronización) en la fila de un operador inicia una sincronización de inmediato. Si no se completa, aparece un diálogo: "La sincronización no se completó. Verifique la conectividad del proveedor e intente nuevamente." — normalmente una señal de un problema de credenciales o de conectividad (pruebe la credencial como se indica arriba).
- **Reiniciar Sincronización** (la acción de reinicio) es una opción más contundente. Advierte primero: elimina los dispositivos sincronizados de ese operador y cualquier unidad que existía solo para esos dispositivos, luego inicia una sincronización desde cero. Úsela solo cuando desee reconstruir la lista de dispositivos de ese operador desde cero.

## El panel de integración

El panel en la parte superior de la página resume el estado de su integración de un vistazo. Muestra conteos como:

- **Operadores (Activos/Totales)**, y cuántos están **Saludables**, **Degradados** y **Desconectados**
- **Dispositivos Totales**, **Dispositivos Asignados**, **Dispositivos sin Asignar**, **Dispositivos Ignorados**
- **Nuevos (24h)**, **Sincronizaciones OK (24h)**, **Sincronizaciones Fallidas (24h)**
- **Duración Promedio de Sincronización**, **Última Sincronización Automática**, **Última Sincronización Manual**
- **Dispositivos por Proveedor/Estado** — un desglose por operador

**La salud del operador** (mostrada aquí y en cada fila de operador) significa:

- **Saludable** — sincronizando con normalidad.
- **Degradado** — funcionando pero con problemas (por ejemplo, sincronizaciones lentas o que fallan parcialmente).
- **Fuera de línea** — no accesible / las sincronizaciones están fallando.
- **Deshabilitado** — el operador ha sido apagado.
- **Desconocido** — aún no hay información de salud.

## Sincronizaciones Recientes

Un historial de las sincronizaciones más recientes (las últimas ejecuciones de sus operadores).

- Columnas: **Operador**, **Origen** (qué inició la ejecución), **Resultado**, **Inicio**, **Fin**, **Dispositivos (+/~/-)** (agregados / actualizados / eliminados), **Posiciones Aceptadas/Leídas**, y **Código de Error**.
- Los valores de **Resultado** incluyen **Exitosa**, **Parcial** (finalizada con algunos problemas), **Fallida**, y **En Ejecución**/**Pendiente** (en progreso). Una ejecución fallida normalmente lleva un **Código de Error** para ayudar a diagnosticar la causa.

## Alertas GPS Abiertas

Lista las alertas abiertas generadas por la integración GPS (hasta las 20 más recientes).

- Columnas: **Tipo de Evento**, **Severidad**, **Estado**, **Módulo de Origen**, y **Visto por Última Vez**.
- La **Severidad** va desde **Crítica** (la más grave), pasando por **Alta** y **Media**, hasta niveles inferiores. Use esta sección para detectar problemas de integración que requieren atención.

## Dispositivos Sincronizados

Los dispositivos descubiertos desde sus proveedores.

- Columnas: **Nombre**, **ID**, **Número de Serie**, **Estado**, **Visto por Primera Vez**, **Visto por Última Vez**, y acciones.
- Filtre la lista con el cuadro **Buscar**, el filtro **Estado**, y el filtro **Operador**, y con los interruptores **Mostrar solo sin asignar** y **Mostrar solo recién agregados**.

**El estado del dispositivo** significa:

- **Sin asignar** — un dispositivo que aún no está vinculado a una unidad (se muestra tanto para dispositivos recién vistos como disponibles).
- **Asignado** — vinculado a una unidad.
- **Ignorado** — deliberadamente oculto de las vistas normales.
- **Eliminado** / **Faltante** — ya no es reportado por el proveedor.

Acciones de fila y en lote:

- **Ignorar** / **No Ignorar** — oculta o muestra un dispositivo. **Ignorar en Lote** / **No Ignorar en Lote** se aplican a todos los dispositivos que muestran actualmente sus filtros.
- **Eliminar** — quita un dispositivo sincronizado (advierte primero; el historial de asignación queda en los registros de auditoría).

## Asignaciones de Dispositivos

Vínculos entre los dispositivos GPS y sus unidades. Esta sección se describe por completo — incluyendo qué significan **Principal** y **Prioridad** y cómo finalizar una asignación — en [20-management.md](20-management.md#asignar-un-dispositivo-a-una-unidad). En resumen: elija una unidad y un dispositivo sin asignar y presione **Asignar Dispositivo**; use **Finalizar Asignación** para detener un vínculo activo.

## Retención de Posiciones

Muestra durante cuánto tiempo se conserva el historial de posiciones y con qué frecuencia se almacenan las posiciones. Estos valores provienen de su suscripción y son de **solo lectura** para los gestores.

- La nota dice: "Estas configuraciones de almacenamiento dependen de su plan de suscripción y son gestionadas por el administrador."
- Campos mostrados: **Historial de Posiciones** (si el historial está habilitado, Sí/No), **Días de Retención**, e **Intervalo de Almacenamiento (Segundos)**.

Para cambiarlos, el equipo de plataforma ajusta las funcionalidades GPS de su cuenta en Administración del Sistema (vea [21-system-administration.md](21-system-administration.md)).

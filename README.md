# Fichaje de monitoras · Guía de montaje (prueba real)

## Estado actual (ya montado)

- **Página de las monitoras:** https://soyyduvan.github.io/fichaje-monitoras/
- **Panel de oficina (solo consulta):** https://soyyduvan.github.io/fichaje-monitoras/oficina.html. El acceso es con el correo de oficina y su contraseña. La contraseña no está escrita en ningún archivo: el programa de Google solo guarda su huella cifrada. Para cambiarla, pide a Claude una huella nueva. Desde el panel también se corrigen fichajes (con motivo) y se saca el resumen mensual.
- **Hoja de Google:** «Fichaje monitoras», en el Google Drive de la oficina.
- **Repositorio:** github.com/SoyyDuvan/fichaje-monitoras.

**Móvil vinculado:** la primera vez que una monitora entra con su PIN, su cuenta queda unida a ese móvil. Pasa lo mismo si borra los datos del navegador: desde otro móvil le saldrá «llama a la oficina». Además, un móvil no puede usar la cuenta de otra monitora.

Para cambiar a una monitora de móvil, en la pestaña **Monitoras** de la Hoja borra sus celdas **Móvil vinculado** y **Vinculado el**. La siguiente vez que entre, su cuenta quedará unida al móvil nuevo.

**Seguridad (revisada el 03/12/2026):**
- Una monitora solo puede tocar sus propios fichajes.
- El texto que llega del móvil no puede convertirse en una fórmula de la Hoja.
- Las horas del futuro se rechazan, y los retrasos grandes se marcan en «Avisos».
- PIN y contraseña de oficina se bloquean 15 minutos después de 5 fallos.
- Cerrar sesión en el panel anula la sesión en el servidor.
- La descarga CSV va protegida contra fórmulas.
- El repositorio público no contiene ninguna contraseña ni dato personal.

**Registro de jornada (art. 34.9 del Estatuto de los Trabajadores, Real Decreto-ley 8/2019):**
- **Registro diario con hora de inicio y fin**, hecho por la propia monitora desde su móvil. Cada tramo (ida y regreso) es una fila de **Fichajes**. También se guarda la hora real a la que llegó al servidor («Recibido inicio/fin»).
- **Se conserva 4 años:** no se borra nada. Las pestañas **Fichajes**, **Puntos GPS** y **Correcciones** están protegidas para que nadie las cambie a mano.
- **Correcciones con rastro:** se hacen solo desde el panel de oficina (abrir el fichaje → «Corregir este fichaje»), con un motivo obligatorio. Cada cambio queda en **Correcciones**: quién, cuándo, valor anterior, valor nuevo y motivo.
- **Acceso de las trabajadoras:** cada monitora ve sus registros por meses en «Ver mis registros» y puede imprimirlos o guardarlos en PDF.
- **Resumen mensual:** en el panel, «Resumen mensual (imprimir / PDF)» saca una hoja por monitora con las horas día a día y el total del mes, con espacio para firmar. Para contratos a tiempo parcial hay que entregarlo con la nómina (art. 12.4.c ET).
- **Inspección o representantes:** desde el panel se descargan los registros en Excel (CSV) o se imprime el resumen.
- **Pendiente de la empresa:** documentar cómo se registra la jornada (consultando a los representantes de los trabajadores, si los hay) y revisarlo con la gestoría. El nuevo real decreto de registro digital aún no está en vigor; cuando se publique, habrá que revisar si pide algo más.

Los pasos de abajo explican cómo se montó, por si hay que repetirlo.

Tiempo aproximado: 20-30 minutos. No hace falta saber programar: solo copiar, pegar y pulsar botones.

Todo queda en internet, así que lo puedes abrir y editar desde la oficina, desde casa o desde el móvil:

- **Hoja de Google** (en Google Drive): es donde se guardan los fichajes. La oficina la consulta aquí.
- **Apps Script** (dentro de la Hoja): es el programa que recibe los fichajes. Es el archivo `Codigo.gs`.
- **GitHub Pages**: publica la página que abren las monitoras, con un enlace https gratis. Es el archivo `index.html`.

Archivos que tienes que tener a mano:

- `Codigo.gs`
- `index.html`
- esta guía

---

## Paso 1 · Crear la Hoja de Google

1. Entra en drive.google.com con la cuenta de Google que vayáis a usar para esto. Mejor la de la empresa; si no hay, sirve la tuya.
2. Pulsa **Nuevo → Hojas de cálculo de Google**.
3. Ponle de nombre **Fichaje monitoras**.

## Paso 2 · Pegar el código de Google

1. Con la Hoja abierta, ve a **Extensiones → Apps Script**. Se abre una pestaña nueva.
2. Borra todo lo que aparece en el editor (`function myFunction() {...}`).
3. Abre `Codigo.gs`, cópialo entero y pégalo en el editor.
4. Pulsa el icono del disquete (**Guardar**). Arriba a la izquierda, cambia el nombre del proyecto a **Fichaje monitoras**.
5. En el desplegable de funciones, junto al botón **Ejecutar**, elige **prepararHoja** y pulsa **Ejecutar**.
6. Google pedirá permiso:
   - Pulsa **Revisar permisos** y elige tu cuenta.
   - Si sale «Google no ha verificado esta aplicación», es normal, porque el programa es tuyo. Pulsa **Configuración avanzada**, luego **Ir a Fichaje monitoras (no seguro)** y después **Permitir**.
7. Vuelve a la pestaña de la Hoja. Ya deberían estar las pestañas **Monitoras**, **Rutas**, **Fichajes** y **Puntos GPS**.

## Paso 3 · Rellenar monitoras y rutas

**Pestaña Monitoras.** Una fila por monitora:

| ID | Nombre y apellidos | NIE / DNI | Cargo | PIN (4 cifras) | Activa (SI/NO) |
|---|---|---|---|---|---|
| M01 | Nombre real | X1234567L | Monitora de transporte escolar | 4821 | SI |

- El **ID** es un código vuestro (M01, M02…). No lo cambies una vez que haya fichajes.
- Cada monitora tiene que tener un **PIN distinto**. Se lo das en persona, nunca por un grupo de WhatsApp.
- Deja la fila de prueba (M01) para tu propia prueba del paso 6. Bórrala antes de dar el enlace a las monitoras.
- Para quitarle el acceso a alguien, pon **NO** en la columna Activa.
- La columna **Condiciones aceptadas** se rellena sola.

**Pestaña Rutas.** Una ruta por fila, con el nombre tal como queréis que lo vean, por ejemplo `Ruta 1 · Mislata – Colegio X`.

## Paso 4 · Publicar el código de Google como aplicación web

1. En Apps Script, pulsa **Implementar → Nueva implementación**.
2. En la rueda de **Seleccionar tipo**, elige **Aplicación web**.
3. Rellena:
   - Descripción: `Fichaje v1`
   - **Ejecutar como: Yo**
   - **Quién tiene acceso: Cualquier usuario.** Las monitoras no tienen que iniciar sesión en Google; el PIN es lo que las identifica.
4. Pulsa **Implementar** y copia la **URL de la aplicación web**. Termina en `/exec`.
5. Compruébala: pégala en el navegador. Debe salir `{"ok":true,"mensaje":"API de fichaje de monitoras funcionando."}`.

## Paso 5 · Preparar la página de las monitoras

1. Abre `index.html` con el Bloc de notas: botón derecho → Abrir con → Bloc de notas.
2. Busca estas dos líneas, casi al principio del código:
   ```
   const API_URL = 'PEGA_AQUI_LA_URL_DE_APPS_SCRIPT';
   const TEL_OFICINA = 'PON_AQUI_EL_TELEFONO';
   ```
3. Sustituye el texto en mayúsculas por la URL del paso 4 y por el teléfono de la oficina. Deja las comillas.
4. Guarda.

## Paso 6 · Publicar la página con GitHub Pages

1. Entra en github.com y pulsa **New** para crear un repositorio:
   - Nombre: `fichaje-monitoras`
   - **Public**. Es obligatorio para GitHub Pages gratis. En el código no hay datos personales: los datos están en la Hoja y protegidos por el PIN.
   - Pulsa **Create repository**.
2. Pulsa **uploading an existing file**, arrastra `index.html` (y esta guía si quieres) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En **Branch** elige `main` y `/ (root)`, y pulsa **Save**.
4. Espera 1-2 minutos y recarga. Arriba aparece tu enlace, del tipo `https://TU-USUARIO.github.io/fichaje-monitoras/`.

## Paso 7 · Probarlo tú primero

1. Abre el enlace en **tu móvil** y entra como la monitora de prueba con su PIN de prueba.
2. Acepta las condiciones y pulsa **Permitir acceso a la ubicación**. Esta vez el móvil sí preguntará.
3. Elige una ruta y pulsa **Empezar**. Camina o viaja unos minutos con la página abierta y pulsa **Terminar** dos veces.
4. En la Hoja, pestaña **Fichajes**, comprueba:
   - las horas,
   - el número de puntos GPS,
   - el enlace **Ver en mapa**, que abre el recorrido en Google Maps.
5. Si todo está bien:
   - borra la fila de prueba en **Monitoras**,
   - borra tus filas de prueba en **Fichajes** y **Puntos GPS**,
   - manda el enlace a las monitoras.

## Paso 8 · Qué decir a las monitoras

- Abrid este enlace en Chrome (Android) o Safari (iPhone). Si queréis tenerlo a mano, usad «Añadir a pantalla de inicio».
- La primera vez: buscad vuestro nombre, poned vuestro PIN, aceptad las condiciones y permitid la ubicación.
- Pulsad **Empezar** cuando suba el primer pasajero y **Terminar** cuando baje el último. Hacedlo en la ida y en el regreso.
- **Dejad la página abierta durante el trayecto.** Si no hay cobertura no pasa nada: los datos se envían solos cuando vuelve.

---

## Editar desde casa (o desde cualquier sitio)

- **Datos** (monitoras, rutas, ver fichajes): abre la Hoja desde drive.google.com.
- **Página de las monitoras**: en github.com abre `index.html`, pulsa el lápiz ✏️, cambia lo que quieras y pulsa **Commit changes**. En 1-2 minutos el enlace se actualiza solo.
- **Código de Google**: desde la Hoja ve a **Extensiones → Apps Script**. **Muy importante:** después de cambiar algo, ve a **Implementar → Gestionar implementaciones**, pulsa el lápiz, elige **Versión: Nueva versión** y pulsa **Implementar**. Así se mantiene la misma URL. Si haces una «Nueva implementación», la URL cambia y tendrías que cambiarla también en `index.html`.

## Problemas frecuentes

| Problema | Solución |
|---|---|
| La página dice «Falta configurar» | La URL del paso 5 no está bien pegada: tiene que empezar por `https://script.google.com/` y terminar en `/exec`. |
| «Sin conexión» al cargar la lista | En el paso 4, «Quién tiene acceso» tiene que ser **Cualquier usuario**. |
| «PIN incorrecto» | Revisa en la Hoja que el PIN tenga 4 cifras y que la columna Activa ponga SI. Tras 5 fallos, la monitora queda bloqueada 15 minutos. |
| No pide permiso de ubicación | Tiene que abrirse desde el enlace https de GitHub, no desde un archivo del móvil. Revisa también que la ubicación del móvil esté encendida. |
| Faltan trozos del recorrido | La monitora salió de la página o bloqueó el móvil. Las horas son correctas igualmente. Lo verás en la columna **Avisos**. |
| Un fichaje se quedó «EN CURSO» | La monitora no pulsó Terminar. Corrígelo a mano en la Hoja: Hora fin, Minutos y Estado = TERMINADO. |

## Límites de esta prueba

- Es una prueba de pocos días y con pocas monitoras. La seguridad es básica (PIN en la Hoja). Para usarlo siempre, conviene pasarlo a la app con usuarios y permisos (Supabase).
- Las horas se toman del reloj del móvil de la monitora.
- El texto de las condiciones es un borrador. Lo debe revisar la gestoría o quien lleve la protección de datos antes de usarlo con datos reales.
- Al terminar la prueba, puedes cortar el acceso en **Implementar → Gestionar implementaciones → Archivar**.

# OmniRoute + Open WebUI: una sola ventana para tus modelos gratis

## Guía exhaustiva profesional y técnica — Versión 2

Preparada el 17 de diciembre de 2026. Sin claves, correos, nombres de cuenta ni datos personales en este documento. Los diagramas son ejemplos genéricos generados para esta guía, no capturas reales.

> **Regla de oro:** ninguna clave API se pega en chats, capturas de pantalla, redes sociales ni repositorios. Las claves viven solo en el panel local de OmniRoute, en la configuración local de Open WebUI y en tu gestor de contraseñas.

---

## 1. Resumen ejecutivo

Sí se puede lo que pediste: conectar varios proveedores gratuitos en un solo software y seguir la misma conversación cuando un modelo se queda sin créditos. La solución usa dos piezas:

- **OmniRoute**: puerta de enlace (gateway) local de IA. Conecta proveedores, expone un endpoint compatible con OpenAI en `http://localhost:20128/v1`, permite combos ordenados y salto automático (fallback) entre proveedores cuando uno falla o agota su cuota.
- **Open WebUI**: ventana de chat que corre en tu computadora. Guarda la conversación en tu disco y permite cambiar de modelo a mitad del mismo hilo sin perder el historial.

La clave conceptual, para entender por qué funciona:

1. El historial vive en Open WebUI, en tu computadora, no en el proveedor.
2. En cada mensaje, Open WebUI vuelve a enviar el historial completo al modelo que vaya a responder.
3. Por eso un modelo nuevo puede continuar donde el anterior se quedó.
4. Contrapartida que no hay que olvidar: un hilo muy largo consume más créditos en **cada** respuesta, porque todo el historial viaja otra vez. Hilos cortos por tema = créditos gratis que rinden más.

![Arquitectura](diagramas/arquitectura.png)

### Qué NO hace esta solución

- No convierte cuentas web gratuitas (ChatGPT, Claude, Kimi en el navegador) en créditos de API. Eso no existe por la vía oficial.
- No hace ilimitado lo gratis: cada proveedor mantiene sus límites de peticiones por minuto/día y de contexto.
- No guarda tu conversación «en la nube de OmniRoute»: si borras tu carpeta de datos sin respaldo, los chats se pierden. El respaldo es tu responsabilidad (sección 12).

---

## 2. Qué es OmniRoute y qué hace cada pieza

OmniRoute es un gateway de IA que se instala en tu propia computadora (paquete npm `omniroute`, requiere Node.js). En vez de que cada aplicación hable con cada proveedor por separado, tus aplicaciones hablan con OmniRoute en un solo endpoint local, y OmniRoute reparte cada petición al proveedor y modelo configurados.

Funciones centrales:

- **Panel local** en `http://localhost:20128`: proveedores, conexiones, modelos, combos, claves API, analítica y costes.
- **Endpoint compatible con OpenAI** en `http://localhost:20128/v1`: cualquier cliente que acepte URL base + clave puede conectarse (Open WebUI, OpenCode, AlphaCode, FCC, etc.).
- **Combos y fallback**: una cadena ordenada de modelos; si el primero devuelve error de cuota (429), error de servidor (5xx) o tarda demasiado, OmniRoute prueba el siguiente sin que cambies de ventana.
- **Claves API locales**: creas una clave de OmniRoute para tus clientes. Las claves reales de cada proveedor quedan guardadas solo dentro de OmniRoute; tus programas nunca ven las claves de los proveedores.
- **Localhost only**: el panel y el endpoint deben quedar solo en tu computadora. Nunca se exponen a internet ni a tu red local sin entender exactamente lo que se está haciendo (sección 14).

![Panel de ejemplo genérico](diagramas/panel-ejemplo.png)

### Piezas del sistema y dónde vive cada dato

| Pieza | Puerto | Dónde guarda datos | Qué pasa si se detiene |
|---|---|---|---|
| OmniRoute | 20128 | Su base de datos local (proveedores, claves, combos) | Ningún cliente puede pedir respuestas |
| Open WebUI | 8080 | Carpeta `DATA_DIR` que tú eliges (chats, usuarios, ajustes) | No ves la ventana; los chats quedan en disco |
| Proveedores (OpenRouter, Groq, AI Studio, NVIDIA) | Internet | Sus servidores | Ese modelo falla; el combo salta al siguiente |

---

## 3. Punto de partida de ejemplo y qué falta instalar

Ejemplo genérico de una PC Windows que ya usa agentes de código con modelos gratis:

| Pieza | Estado de ejemplo | Acción pendiente |
|---|---|---|
| OmniRoute | Instalado; panel en `localhost:20128` | Arrancarlo y activar la conexión de OpenRouter |
| Conexión OpenRouter en OmniRoute | Creada, pero **desactivada** | Activarla; dejar solo modelos `:free` / `openrouter/free` |
| Clave OpenRouter | Creada y probada con modelo `:free` | Ninguna, salvo no exponerla |
| Clave NVIDIA (nivel gratis) | Disponible | Conectarla en OmniRoute (opcional, recomendado) |
| Agentes de código (FCC, AlphaCode, OpenCode) | Instalados | Opcional: conectarlos al endpoint |
| uv / uvx | Instalado | Sirve para arrancar Open WebUI sin Docker |
| Node.js / npm | Instalado | Verificar versión si OmniRoute se actualiza |
| Terminal | CMD o PowerShell | Usar los comandos de tu shell |
| **Open WebUI** | **No instalado** | **Es lo único nuevo por instalar** |
| Claves Groq y Google AI Studio | No creadas todavía | Opcional: crearlas gratis y conectarlas |

Conclusión del ejemplo: falta **una sola instalación** (Open WebUI, con `uvx`, sin Docker) y **una activación** (OpenRouter dentro de OmniRoute). Todo lo demás es configuración y pruebas.

---

## 4. Requisitos y verificación previa

Haz esta verificación completa **antes** de instalar. Cada comando dice qué debes ver. Si algo no coincide, detente y resuelve eso primero; instalar encima de un problema solo lo esconde.

### 4.1 Sistema y terminal

- Windows 10 u 11, sesión de usuario normal (no necesitas administrador para esta ruta).
- Terminal: tu WezTerm abre en **CMD** (Símbolo del sistema). PowerShell es la opción 1 de tu menú. Los comandos de esta guía vienen primero en CMD y luego su equivalente en PowerShell. **No mezcles sintaxis**: un comando de PowerShell pegado en CMD falla, y al revés.
- Cómo saber en qué terminal estás: el prompt de CMD se ve como `C:\Users\tu-usuario>`; el de PowerShell empieza con `PS C:\Users\tu-usuario>`.

### 4.2 Verificar herramientas (CMD)

```bat
node --version
npm --version
uv --version
uvx --version
omniroute --version
```

Qué debes ver: un número de versión por comando, sin errores. OmniRoute requiere Node.js moderno (la documentación del proyecto pide Node 22.22.2+ o 24.x); si `node --version` muestra algo menor, actualiza Node antes de tocar OmniRoute.

Si un comando responde «no se reconoce como un comando interno o externo»:

1. Cierra la terminal y abre una nueva (el PATH se lee al abrir).
2. Si sigue, la herramienta no está instalada o no quedó en el PATH. No sigas con la guía hasta resolverlo.

Equivalente en PowerShell: los mismos comandos, tal cual.

### 4.3 Verificar puertos libres (20128 y 8080)

En CMD:

```bat
netstat -ano | findstr :20128
netstat -ano | findstr :8080
```

Qué debes ver:

- **Sin resultados**: el puerto está libre. Perfecto para arrancar ese servicio.
- **Una línea con `LISTENING`**: algo ya escucha ahí. Si es el propio OmniRoute (20128) u Open WebUI (8080) porque ya los arrancaste, es correcto. Si es otro programa, tienes un conflicto: o cierras ese programa o cambias el puerto de Open WebUI a 8081 (sección 15). El puerto 20128 de OmniRoute no se cambia a la ligera, porque todos tus clientes apuntan ahí.

En PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 20128,8080 -ErrorAction SilentlyContinue
```

### 4.4 Espacio en disco y red

- Espacio libre recomendado: **al menos 5 GB**. Open WebUI con `uvx` descarga Python 3.12 y dependencias la primera vez (puede pasar de 1 GB con su pila de modelos locales de embeddings/voz). OmniRoute ya está instalado, pero sus actualizaciones también descargan.
- Red: la primera instalación descarga paquetes; hazla con WiFi estable, no con datos móviles limitados. Después, el uso diario solo consume lo que pidan los modelos en la nube.
- Si tu conexión pasa por un proxy o red con restricciones, las descargas de `uvx`/npm pueden fallar con errores de certificado o de conexión. En ese caso no desactives la seguridad: revisa primero si es la red.

### 4.5 Antivirus y firewall

- Al arrancar Open WebUI u OmniRoute, Windows Defender Firewall puede preguntar si permites la conexión. Como ambos deben quedar en **localhost only** (`127.0.0.1`), la respuesta segura es **cancelar / no permitir** el acceso desde la red: el uso local sigue funcionando sin abrir el firewall.
- Si el antivirus bloquea un ejecutable de Python, Node u OmniRoute, **no desactives el antivirus**. Anota qué archivo bloqueó y por qué; en instalaciones anteriores el antivirus bloqueó scripts puntuales y la solución fue no forzarlos. Un bloqueo así se revisa caso por caso.
- Nunca descargues estos programas de sitios de terceros: OmniRoute se instala con npm y Open WebUI con `uvx` desde PyPI, que son las rutas oficiales.

### 4.6 Respaldo previo

Antes de cambiar configuración:

- Si ya tuvieras chats en Open WebUI, respalda su carpeta de datos (sección 12). En la primera instalación aún no hay nada que respaldar.
- Anota en un lugar seguro qué proveedores tienes conectados en OmniRoute y el orden de tu combo, por si hay que reconstruirlo. Sin claves en esa nota.

---

## 5. Orden completo de la instalación guiada

Este es el mapa; cada paso se detalla en su sección. No saltes pasos: cada uno se prueba antes de seguir.

1. Verificación previa (sección 4).
2. Arrancar OmniRoute y abrir su panel (sección 6).
3. Activar OpenRouter en OmniRoute, solo `:free`, prueba de mensaje (sección 7).
4. Crear la clave API local de OmniRoute (sección 8).
5. Instalar/arrancar Open WebUI con `uvx` (sección 9).
6. Crear la cuenta administradora local de Open WebUI (sección 10).
7. Conectar Open WebUI al endpoint de OmniRoute (sección 11).
8. Prueba de cambio de modelo sin perder el hilo (sección 11).
9. Agregar más proveedores gratis, uno por uno con prueba (sección 13).
10. Crear/ajustar el combo de fallback (sección 13).
11. Opcional: conectar OpenCode/AlphaCode/FCC al mismo endpoint (sección 13).
12. Checklist final de verificación (sección 16).

---

## 6. Paso 1: arrancar OmniRoute

En CMD o PowerShell (mismo comando):

```bat
omniroute
```

Qué debes ver: mensajes de arranque y las direcciones del panel y la API, típicamente:

```text
Dashboard: http://localhost:20128
API Base:  http://localhost:20128/v1
```

Reglas de esta ventana:

- Déjala abierta mientras uses el sistema. Si la cierras, OmniRoute se detiene y ningún cliente responde.
- Para detenerlo: `Ctrl+C` en esa ventana.
- Si el comando dice que el puerto 20128 ya está en uso, OmniRoute probablemente ya está corriendo en otra ventana: abre el panel en el navegador y compruébalo antes de arrancar otra copia. Dos copias peleando por el puerto es una fuente clásica de errores raros.

Abre en el navegador: `http://localhost:20128`. Debe cargar el panel. Si el panel pide crear contraseña de administrador local la primera vez, crea una fuerte y guárdala en tu gestor de contraseñas. Esa contraseña protege tus claves de proveedor: trátala como tal.

**Seguridad al arrancar:** si OmniRoute muestra una advertencia de que escucha en `0.0.0.0` sin requerir clave API, significa que otros dispositivos de tu red podrían usar tus proveedores. La corrección es limitarlo a tu computadora: arráncalo con la variable de entorno que lo ata a loopback. En CMD:

```bat
set OMNIROUTE_SERVER_HOST=127.0.0.1
omniroute
```

En PowerShell:

```powershell
$env:OMNIROUTE_SERVER_HOST="127.0.0.1"; omniroute
```

Y en el panel, activa la exigencia de clave API para el endpoint si la opción existe en tu versión. Localhost + clave local es la combinación segura.


---

## 7. Paso 2: activar OpenRouter en OmniRoute (solo `:free`)

Tu conexión de OpenRouter ya existe en OmniRoute, pero quedó desactivada. Actívala así:

1. Panel `http://localhost:20128` → **Proveedores / Conexiones**.
2. Localiza la conexión de OpenRouter y enciende su interruptor (de desactivada a activada).
3. Revisa los modelos habilitados: deja **solo** modelos cuyo nombre termine en `:free` y/o el enrutador `openrouter/free`. Desactiva cualquier modelo de pago de la lista. Esto es tu protección contra cargos: si un modelo de pago quedara activo en un combo, una petición podría consumir saldo.
4. No pegues tu clave de OpenRouter en ningún otro sitio: ya está guardada en OmniRoute. Si alguna vez necesitas reponerla, se pega solo en este panel, nunca en chat ni en capturas. Si tomas una captura del panel para pedir ayuda, tapa antes cualquier clave visible, aunque se vea «enmascarada» parcialmente.

### Prueba de mensaje obligatoria

1. En el panel, usa la **prueba de mensaje** (playground / test) de la conexión o del modelo `openrouter/free`.
2. Envía algo corto, por ejemplo: `Responde solo: OK`.
3. Qué debes ver: una respuesta del modelo, sin error de cuota ni de clave.

Si la prueba falla, no sigas a Open WebUI: el problema está en el proveedor y hay que resolverlo aquí (sección 15). Conectar un cliente encima de un proveedor que no responde solo multiplica los lugares donde buscar el fallo.

### Sobre los límites gratis de OpenRouter

- Los modelos `:free` tienen límites de peticiones por minuto y por día, y a veces se saturan (error 429) en horas pico. No es tu instalación: es el nivel gratuito.
- El enrutador `openrouter/free` elige entre modelos gratis disponibles, lo que ayuda cuando uno concreto está saturado.
- Gratis no es ilimitado y las condiciones pueden cambiar: revisa de vez en cuando que tus modelos sigan marcados `:free`.

---

## 8. Paso 3: crear la clave API local de OmniRoute

Esta clave es la que usarán Open WebUI y tus demás programas. No es la clave de ningún proveedor.

1. Panel → **Endpoints / Claves API** (el nombre exacto puede variar según la versión).
2. Crea una clave nueva y ponle un nombre que te diga para qué es, por ejemplo `open-webui-local`.
3. Cópiala y pégala directamente en el paso de conexión de Open WebUI (sección 11) o guárdala en tu gestor de contraseñas. No la mandes por chat, no la dejes en un archivo de texto en el Escritorio, no salga en capturas.
4. Si un día sospechas que se filtró, revócala en el panel y crea otra: tus proveedores no se ven afectados, solo hay que actualizar la clave en tus clientes.

Buenas prácticas:

- Una clave por cliente (una para Open WebUI, otra para OpenCode, etc.) permite revocar una sin tumbar las demás.
- La clave local solo sirve en tu computadora si OmniRoute está en localhost only. Aun así, trátala como secreto.

---

## 9. Paso 4: instalar y arrancar Open WebUI con `uvx`

Open WebUI se instala aquí por la ruta Python con `uv`, que es una de las rutas oficiales documentadas y evita instalar Docker. La documentación oficial indica que una instalación nativa en Windows con pip, uv o Conda es adecuada para uso personal.

### 9.1 La carpeta de datos (`DATA_DIR`) es obligatoria

`DATA_DIR` le dice a Open WebUI dónde guardar chats, usuarios y ajustes. Sin `DATA_DIR`, los datos quedan dentro de la caché de `uvx`, y un `uv cache clean` puede borrarlos. Con `DATA_DIR`, tus chats viven en una carpeta tuya, respaldable. Este es el detalle que más pérdida de datos causa cuando se omite.

### 9.2 Comando en CMD (tu terminal por defecto)

```bat
mkdir %USERPROFILE%\open-webui-data 2>nul
cd /d %USERPROFILE%
set DATA_DIR=%USERPROFILE%\open-webui-data
uvx --python 3.12 open-webui@latest serve --host 127.0.0.1 --port 8080
```

Qué hace cada línea:

- `mkdir ... 2>nul`: crea la carpeta de datos si no existe; si ya existe, el error se oculta y no pasa nada.
- `cd /d %USERPROFILE%`: te coloca en tu carpeta de usuario. Importante: Open WebUI guarda su llave de sesión `.webui_secret_key` en la carpeta desde la que arranca; arrancar siempre desde el mismo sitio evita que te cierre la sesión en cada arranque.
- `set DATA_DIR=...`: fija la carpeta de datos para esta ventana.
- `uvx --python 3.12 open-webui@latest serve`: descarga (la primera vez) y arranca Open WebUI con Python 3.12, que es la versión de la ruta oficial con uv.
- `--host 127.0.0.1`: **solo tu computadora** puede entrar. Sin esto, el valor por defecto puede escuchar en toda tu red local.
- `--port 8080`: el puerto de la ventana de chat.

Qué debes ver: líneas de descarga la primera vez (tarda unos minutos; no cierres la ventana), luego mensajes de arranque y una línea indicando que el servidor corre en el puerto 8080 (algo como `Uvicorn running on http://127.0.0.1:8080`). La ventana debe quedarse abierta mientras chateas. Para detener: `Ctrl+C`.

### 9.3 Equivalente en PowerShell

```powershell
mkdir $env:USERPROFILE\open-webui-data -Force | Out-Null
cd $env:USERPROFILE
$env:DATA_DIR="$env:USERPROFILE\open-webui-data"
uvx --python 3.12 open-webui@latest serve --host 127.0.0.1 --port 8080
```

Ojo: en PowerShell las variables se escriben `$env:NOMBRE` y en CMD `%NOMBRE%`. Pegar la sintaxis de uno en el otro es el error más común de esta instalación.

### 9.4 Si `uv` no estuviera instalado

En tu caso `uv` ya está instalado. Si algún día reinstalas Windows, la ruta oficial para instalar uv en Windows es, en PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Después cierra esa terminal y abre una nueva para que el PATH se actualice, y verifica con `uv --version`.

### 9.5 Primera descarga: qué es normal y qué no

Normal:

- Descargas largas la primera vez y mensajes de instalación de paquetes.
- Advertencias menores de paquetes (warnings) que no detienen el arranque.
- Que la primera carga de la página tarde un poco.

No normal (detente y revisa, sección 15):

- Errores en rojo que terminan el proceso y te devuelven el prompt.
- Que pida permisos de administrador: esta ruta no los necesita.
- Que el antivirus bloquee archivos: no lo desactives; anota el detalle.

---

## 10. Paso 5: crear la cuenta administradora local

1. Con Open WebUI corriendo, abre `http://localhost:8080`.
2. Crea la primera cuenta: será la **administradora local** de tu ventana. No es una suscripción ni una cuenta en la nube; vive en tu carpeta `DATA_DIR`.
3. Usa una contraseña fuerte y guárdala en tu gestor. Si la pierdes, recuperar el acceso puede obligar a tocar la base de datos local o empezar de cero.
4. No crees cuentas para otras personas ni actives registro abierto: es tu ventana personal en localhost. Si la opción de registro público aparece activada, desactívala en el panel de administración.

Qué debes ver: entras a la interfaz de chat, parecida a la de cualquier asistente web, todavía sin modelos hasta completar la conexión siguiente.

---

## 11. Paso 6: conectar Open WebUI con OmniRoute y probar

### 11.1 Conexión

1. En Open WebUI: foto de perfil → **Admin Panel** → **Settings** → **Connections**.
2. En la sección **OpenAI API**, agrega una conexión con:
   - **URL:** `http://localhost:20128/v1`
   - **Clave:** la clave API **local de OmniRoute** del paso 3 (no la de OpenRouter, no la de NVIDIA).
3. Guarda. Qué debes ver: la lista de modelos que OmniRoute tenga activos aparece en el selector de modelos del chat.

Errores típicos en este paso:

- URL sin `/v1` al final, o con `/v1/` duplicado: debe ser exactamente `http://localhost:20128/v1`.
- Clave de proveedor pegada aquí: Open WebUI solo debe conocer la clave local de OmniRoute.
- OmniRoute detenido: la conexión guarda, pero no aparecen modelos. Arranca OmniRoute y recarga.

### 11.2 Prueba de cambio de modelo sin perder el hilo

Esta prueba demuestra que lograste el objetivo. Hazla completa:

1. Chat nuevo. Elige un modelo `:free` (o `openrouter/free`).
2. Pregunta algo corto y memorable, por ejemplo: `Mi palabra clave de prueba es caña. Respóndeme solo: guardada.`
3. Sin salir del chat, cambia el modelo en el selector superior a otro modelo distinto (otro `:free` o el combo de OmniRoute).
4. Pregunta: `¿Cuál es mi palabra clave de prueba?`
5. Qué debes ver: el modelo nuevo responde «caña». Eso prueba que el historial vive en tu PC y viaja al modelo que responda.

Si aparece un modelo tipo **combo** o **auto** de OmniRoute en la lista, úsalo como modelo principal del día a día: es el que salta solo entre proveedores cuando uno se queda sin créditos, sin que tú cambies nada.

### 11.3 Prueba de fallo controlado (recomendada)

Para comprobar el fallback sin esperar a quedarte sin créditos:

1. Con el combo como modelo, haz una pregunta y confirma que responde.
2. En OmniRoute, desactiva temporalmente la conexión del primer proveedor del combo.
3. Haz otra pregunta en el mismo chat. Qué debes ver: responde otro proveedor, quizá tardando un poco más.
4. Vuelve a activar la conexión desactivada. No dejes el sistema en estado de prueba.


---

## 12. Uso diario, respaldo y restauración

### 12.1 Arranque diario (orden importa)

1. Arranca OmniRoute: `omniroute` (con `OMNIROUTE_SERVER_HOST=127.0.0.1` si aplicaste la sección 6). Deja la ventana abierta.
2. Arranca Open WebUI con el comando de la sección 9, siempre desde tu carpeta de usuario y con el mismo `DATA_DIR`. Deja la ventana abierta.
3. Abre `http://localhost:8080` y chatea.

Para detener: `Ctrl+C` en cada ventana, primero Open WebUI y luego OmniRoute. Cerrar la ventana de golpe también los detiene, pero `Ctrl+C` es la salida limpia que evita archivos a medio escribir.

Consejo práctico: crea un archivo `arrancar-ia.bat` en tu carpeta de usuario con los comandos de Open WebUI, para no teclearlos cada día. Sin claves dentro del archivo: la clave de OmniRoute ya quedó guardada en la configuración de Open WebUI.

### 12.2 Qué respaldar

- **Open WebUI:** la carpeta completa `%USERPROFILE%\open-webui-data` (chats, usuarios, ajustes, archivos subidos) **y** el archivo `.webui_secret_key` de tu carpeta de usuario (llave de sesión; sin ella, todos deben iniciar sesión de nuevo).
- **OmniRoute:** su configuración vive en su base de datos local. Antes de actualizar OmniRoute, respalda su carpeta de datos según indique tu versión (típicamente bajo tu carpeta de usuario, p. ej. `.omniroute`). Ojo: ese respaldo contiene tus claves de proveedor; guárdalo cifrado o al menos fuera de carpetas sincronizadas públicas, y nunca lo subas a GitHub.

### 12.3 Cómo respaldar bien

1. Detén Open WebUI con `Ctrl+C` (copiar la base de datos con el servidor corriendo puede dar una copia inconsistente).
2. Copia la carpeta con fecha en el nombre, por ejemplo `open-webui-data-2026-12-17`.
3. Guarda la copia en otro disco o memoria USB. Un respaldo en el mismo disco no protege contra la falla de ese disco.

En CMD, ejemplo de copia:

```bat
xcopy %USERPROFILE%\open-webui-data %USERPROFILE%\respaldos\open-webui-data-2026-12-17 /E /I /H
```

### 12.4 Restaurar

1. Detén Open WebUI.
2. Renombra la carpeta actual (no la borres hasta comprobar): `open-webui-data` → `open-webui-data-vieja`.
3. Copia el respaldo como `open-webui-data`.
4. Arranca Open WebUI igual que siempre y verifica que tus chats y tu cuenta están ahí.
5. Si algo sale mal, borra la carpeta restaurada y devuelve el nombre a la vieja: vuelves al estado anterior.

### 12.5 Hábitos que ahorran créditos gratis

- Un chat por tema; cierra hilos largos y empieza uno nuevo con un resumen pegado si necesitas continuidad.
- Preguntas claras y cortas: el historial completo viaja en cada mensaje.
- Si un modelo `:free` está saturado, el combo salta solo; no reintentes diez veces a mano, eso quema tu cuota por minuto.

---

## 13. Agregar funciones: proveedores, combos y otros clientes

### 13.1 Proveedores gratuitos, uno por uno

Agrega proveedores **de uno en uno y con prueba de mensaje después de cada uno**. Si agregas tres a la vez y algo falla, no sabrás cuál fue.

| Proveedor | Qué conectar | Cuidado principal |
|---|---|---|
| OpenRouter | Modelos `:free` y `openrouter/free` | Que ningún modelo de pago quede activo |
| Groq | Clave API del nivel gratuito | Límites por minuto/día; modelos cambian de nombre |
| Google AI Studio | Clave API gratuita de Gemini | Límites del nivel gratis; no usar datos sensibles |
| NVIDIA | Clave de modelos NIM nivel gratis | Verificación automática puede no estar disponible; eso no significa clave mala |

Reglas para todos:

- La clave se crea en el sitio oficial del proveedor y se pega **solo** en el panel local de OmniRoute.
- Ninguna clave en chat, capturas, correo, notas sin cifrar ni repositorios.
- Si una clave se expone (captura, chat, repositorio), se revoca y se crea otra. No hay «a ver si nadie la vio».
- Lee los límites del nivel gratuito antes de culpar a la instalación: 429 casi siempre es cuota, no error tuyo.

### 13.2 Combos y fallback bien armados

Un combo es una lista ordenada de modelos. Orden sensato para costo cero:

1. `openrouter/free` (elige entre gratis disponibles).
2. Un modelo `:free` concreto y estable de OpenRouter.
3. Un modelo gratuito de Groq.
4. Un modelo gratuito de Google AI Studio.
5. Un modelo gratuito de NVIDIA.

![Flujo de salto entre proveedores](diagramas/fallback.png)

Criterios para ajustar el orden con el tiempo:

- El que más responde sin 429 va primero; revisa la analítica del panel una vez por semana al principio.
- Mezcla proveedores: si todos los del combo son del mismo proveedor, su límite te detiene igual.
- No metas modelos de pago «por si acaso» si tu regla es costo cero: el fallback llegará a ellos justo cuando estés sin créditos gratis, que es cuando menos quieres un cargo.
- Estrategias tipo «auto» de OmniRoute (equilibrado, rápido, barato) pueden servir como combo principal si tu versión las ofrece; pruébalas con la prueba de fallo controlado (11.3) antes de confiar.

### 13.3 Conectar OpenCode, AlphaCode y FCC al mismo endpoint

El mismo endpoint `http://localhost:20128/v1` con una clave local de OmniRoute puede alimentar tus otras herramientas, si aceptan proveedor compatible con OpenAI:

- **OpenCode:** agrega un proveedor compatible con OpenAI con URL base `http://localhost:20128/v1`, tu clave local y el modelo combo.
- **AlphaCode:** proveedor compatible con OpenAI apuntando a OmniRoute, en vez de pegar claves de proveedor por separado.
- **FCC:** como proveedor adicional según su configuración, si la versión lo permite.

Ventajas: una sola clave local por cliente, claves de proveedor en un solo lugar, fallback también para programar.

Cuidados que no se negocian:

- **Datos reales fuera:** los modelos gratis son en la nube. No abras carpetas con padrones, nombres, NSS, CURP ni datos de personas en agentes conectados a modelos en la nube. Prueba primero en una carpeta segura con archivos de ejemplo.
- Crea una clave local distinta por cliente (sección 8) para poder revocar una sin afectar las demás.
- Si un cliente no acepta URL personalizada, no lo fuerces con trucos: déjalo con su conexión actual.

### 13.4 Otras funciones del panel que vale la pena conocer

- **Analítica y costes:** qué proveedor respondió, errores de cuota y consumo. Úsala para ordenar el combo.
- **Modelos:** activa solo los que uses; una lista corta y gratis es más fácil de auditar que cientos de modelos.
- **Claves API locales:** crear, nombrar y revocar (sección 8).
- Lo que no entiendas del panel (proxies, interceptación, ajustes avanzados de clientes), déjalo como está. Tocar opciones sin saber su efecto es la causa número uno de «dejó de funcionar y no sé por qué».

---

## 14. Seguridad: lo que puede ocasionar problema si se pasa por alto

### 14.1 Localhost only, siempre

- Open WebUI con `--host 127.0.0.1` y OmniRoute atado a `127.0.0.1` (sección 6). Así solo tu computadora puede entrar.
- **Nunca** publiques estos puertos en tu router (port forwarding), ni los expongas con túneles, sin un diseño de seguridad completo: quien entre puede gastar tus créditos y leer tus chats.
- Si el firewall pregunta, no permitas acceso desde la red para uso local (sección 4.5).
- En redes que no controlas (WiFi público, trabajo), localhost sigue siendo tu computadora, pero los modelos en la nube viajan por esa red: usa solo proveedores con HTTPS, que es lo normal.

### 14.2 Cuentas web no son API; juntar cuentas arriesga baneo

- Tus cuentas gratuitas de ChatGPT, Claude o Kimi **en la web** no son créditos de API. No se conectan pegando correo y contraseña en OmniRoute ni en ningún gateway.
- Juntar muchas cuentas de correo para repartir créditos, o usar cookies de sesión web para simular API, puede violar los términos de cada servicio y arriesgar baneo de las cuentas. Algunas funciones de gateways permiten conectar suscripciones por OAuth oficial; aun así, revisa los términos del proveedor antes de usarlas, y prefiere siempre claves API de niveles gratuitos oficiales.
- Lo seguro y gratuito: **OpenRouter `:free`, Groq, Google AI Studio y NVIDIA**, cada uno con su clave oficial y sus límites.

### 14.3 Claves y contraseñas

- Claves de proveedor: solo en OmniRoute. Clave local de OmniRoute: solo en tus clientes y tu gestor. Contraseñas de paneles locales: fuertes y en el gestor.
- Ninguna clave en chats (ni conmigo), capturas, videos, infografías, repositorios ni archivos `.env` que se compartan.
- Antes de compartir una captura del panel, tapa claves, correos y nombres de cuenta. «Parcialmente visible» sigue siendo visible.
- Clave expuesta = clave revocada y regenerada. Sin excepciones.

### 14.4 Datos que nunca deben entrar a modelos en la nube

- Padrones, listas de productores o cortadores, NSS, CURP, salarios, datos de salud, contraseñas, documentos internos.
- Para probar agentes de programación, carpeta segura con datos de ejemplo ficticios.
- Recuerda: «la conversación se guarda en mi PC» no significa «el modelo no ve mi mensaje». Cada mensaje viaja al proveedor que responda.

### 14.5 Límites gratis y cargos sorpresa

- Deja activos solo modelos `:free`/gratuitos en cada proveedor y en el combo.
- Si un proveedor pide tarjeta para el nivel gratis, decide conscientemente: sin tarjeta no hay cargo posible; con tarjeta, revisa que no haya recarga automática activada.
- Revisa una vez al mes que tus modelos sigan siendo gratuitos: los catálogos cambian.


---

## 15. Fallas comunes y su solución

Diagnóstico general antes de tocar nada: ¿OmniRoute corre? ¿Su prueba de mensaje responde? ¿Open WebUI corre? Responder en ese orden localiza casi todo.

| Falla | Causa probable | Solución |
|---|---|---|
| El panel `localhost:20128` no carga | OmniRoute detenido o ventana cerrada | Arranca `omniroute`; deja la ventana abierta |
| `omniroute` dice puerto en uso | Ya corre en otra ventana | Abre el panel; no arranques una segunda copia |
| OpenRouter no responde en la prueba | Conexión desactivada, clave mala o cuota | Activa la conexión; revisa solo `:free`; espera si es 429 |
| Error 429 / «rate limit» | Cuota gratis del minuto/día agotada o modelo saturado | Espera, usa `openrouter/free` o el combo con más proveedores |
| `uvx` no se reconoce | Terminal vieja o uv no instalado | Terminal nueva; verifica `uv --version`; reinstala uv si falta (9.4) |
| Sintaxis rara al pegar comandos | Comando de CMD en PowerShell o al revés | Revisa el prompt (`PS` = PowerShell) y usa la versión correcta |
| Puerto 8080 ocupado | Otro programa lo usa | Arranca con `--port 8081` y abre `http://localhost:8081` |
| La página 8080 no carga | Open WebUI aún descargando/arrancando, o se detuvo | Espera la línea de arranque; revisa errores en su ventana |
| Me cierra la sesión en cada arranque | Arrancaste desde otra carpeta (`.webui_secret_key` distinta) | Arranca siempre desde `%USERPROFILE%` |
| No aparecen modelos en Open WebUI | OmniRoute detenido, URL mal escrita o conexión sin guardar | URL exacta `http://localhost:20128/v1`; OmniRoute corriendo; recarga |
| Error de clave en Open WebUI | Pegaste clave de proveedor en vez de la local | Debe ser la clave API de OmniRoute (sección 8) |
| El modelo «no recuerda» | Cambiaste de chat, no de modelo; o hilo nuevo | Cambia el modelo dentro del mismo hilo (11.2) |
| Respuestas cortadas o lentas | Límite gratis, contexto del hilo muy largo | Hilo nuevo por tema; combo más amplio; pregunta más corta |
| Todo funcionaba y dejó de funcionar | Actualización, proveedor caído o cuota | Prueba de mensaje en OmniRoute; revisa analítica; respaldo antes de actualizar |
| Antivirus bloquea un archivo | Falso positivo o script no confiable | No desactives el antivirus; anota archivo y motivo; revisa caso por caso |
| Firewall pide permiso | Primera vez que escucha un puerto | Para uso local, no permitas acceso desde la red |

Regla de oro del diagnóstico: cambia **una cosa a la vez** y prueba. Cambiar tres cosas convierte un problema simple en un misterio.

---

## 16. Actualización y desinstalación limpia

### 16.1 Actualizar Open WebUI

Con la ruta `uvx ... open-webui@latest`, cada arranque puede traer la versión más reciente. Eso es cómodo, pero una actualización mayor puede migrar la base de datos al arrancar, y las migraciones no siempre tienen vuelta atrás. Por eso:

1. Respalda `open-webui-data` antes de actualizar (12.3), sobre todo si llevas semanas sin arrancar y saltarás varias versiones.
2. Arranca y verifica: entras con tu cuenta, tus chats están, los modelos aparecen.
3. Si algo se rompe, restaura el respaldo (12.4) y considera fijar una versión concreta en el comando en vez de `@latest` hasta que se resuelva.

### 16.2 Actualizar OmniRoute

1. Respalda su carpeta de datos (12.2) — contiene tus claves; guárdala protegida.
2. Detén OmniRoute con `Ctrl+C`.
3. Actualiza con npm:

```bat
npm install -g omniroute@latest
omniroute --version
```

4. Arranca, abre el panel y verifica: conexiones activas, solo modelos gratis, prueba de mensaje, combo intacto.
5. Si la actualización rompe algo, reinstala la versión anterior que tenías anotada (`npm install -g omniroute@3.8.55`) y restaura el respaldo si hace falta.

Nunca actualices OmniRoute y Open WebUI el mismo día si puedes evitarlo: si algo falla, sabrás cuál de los dos fue.

### 16.3 Desinstalar Open WebUI (limpio)

1. Detén el servidor con `Ctrl+C`.
2. Limpia la caché de uv si quieres recuperar espacio:

```bat
uv cache clean
```

3. Borra los datos **solo si** quieres eliminar chats y usuarios para siempre: elimina la carpeta `%USERPROFILE%\open-webui-data` y el archivo `.webui_secret_key`. Si piensas volver, respáldalos y no los borres.

### 16.4 Desinstalar OmniRoute (limpio)

1. Detén OmniRoute con `Ctrl+C`.
2. Desinstala el paquete:

```bat
npm uninstall -g omniroute
```

3. Su carpeta de datos local (con tus claves de proveedor) no siempre se borra sola: si ya no lo usarás, elimínala tú mismo para no dejar claves olvidadas en el disco. Si piensas volver, respáldala protegida.
4. Revoca en cada proveedor las claves que ya no uses. Clave que no se usa y sigue viva es riesgo sin beneficio.

---

## 17. Checklist final de verificación

Marca cada punto solo cuando lo hayas **visto** funcionar:

- [ ] `node`, `npm`, `uv`, `uvx` y `omniroute` responden con su versión.
- [ ] Puertos 20128 y 8080 sin conflictos (o conflicto resuelto a propósito).
- [ ] OmniRoute arranca, panel carga en `http://localhost:20128`, atado a localhost.
- [ ] Contraseña del panel de OmniRoute creada y guardada en el gestor.
- [ ] Conexión OpenRouter activa, solo modelos `:free` / `openrouter/free`.
- [ ] Prueba de mensaje en OmniRoute responde.
- [ ] Clave API local de OmniRoute creada, nombrada y guardada en el gestor.
- [ ] Open WebUI arranca con `DATA_DIR` fijo y `--host 127.0.0.1 --port 8080`.
- [ ] Cuenta administradora local creada; registro público desactivado.
- [ ] Conexión OpenAI en Open WebUI: `http://localhost:20128/v1` + clave local.
- [ ] Modelos visibles en el selector del chat.
- [ ] Prueba de cambio de modelo sin perder el hilo: aprobada (11.2).
- [ ] Prueba de fallo controlado del combo: aprobada (11.3).
- [ ] Combo armado solo con modelos gratuitos de varios proveedores.
- [ ] Respaldo de `open-webui-data` hecho y guardado fuera del disco principal.
- [ ] Ninguna clave en chats, capturas, archivos compartidos ni repositorios.
- [ ] Sé arrancar y detener ambos servicios, y en qué orden.

### Checklist rápido de problemas (cuando algo falle)

- [ ] ¿OmniRoute está corriendo? ¿Su panel carga?
- [ ] ¿La prueba de mensaje de OmniRoute responde? ¿Es 429 de cuota?
- [ ] ¿Open WebUI está corriendo en su ventana, sin errores en rojo?
- [ ] ¿Arranqué desde `%USERPROFILE%` con el mismo `DATA_DIR`?
- [ ] ¿La URL es exactamente `http://localhost:20128/v1` y la clave es la local?
- [ ] ¿Estoy en la terminal correcta para el comando que pegué (CMD vs PowerShell)?
- [ ] ¿Cambié solo una cosa y volví a probar?

---

## 18. Fuentes verificadas el 17 de diciembre de 2026

- Open WebUI, Quick Start (rutas oficiales Docker/Python/uv, Windows uso personal, `DATA_DIR`, `--host`/`--port`, `.webui_secret_key`, desinstalación y actualización): https://docs.openwebui.com/getting-started/quick-start
- Open WebUI, instalación con uv en Windows (`$env:DATA_DIR=...; uvx --python 3.12 open-webui@latest serve`, puerto 8080): misma página, sección «Installation with uv».
- OmniRoute, endpoint compatible con OpenAI en `localhost:20128/v1`, panel, combos y fallback: documentación y repositorio del proyecto (paquete npm `omniroute`) y guía de autoalojamiento: https://pinggy.io/es/amp/blog/autoalojar-omniroute-gateway-ia/
- Advertencia de seguridad de OmniRoute (escuchar en `0.0.0.0` sin clave; atar a `127.0.0.1` y exigir clave API): mensajes de arranque y documentación del proyecto.

Nota de vigencia: OmniRoute y Open WebUI se actualizan seguido. Antes de una instalación nueva o una actualización mayor, contrasta comandos y pantallas con la documentación oficial vigente. Si la pantalla no coincide con esta guía, manda la documentación oficial y esta guía se actualiza.

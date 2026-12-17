# Una sola ventana para tus modelos gratis: OmniRoute + Open WebUI

Guía profesional y técnica en español para conectar varios proveedores gratuitos de IA en un solo software local, sin perder la conversación cuando un modelo se queda sin créditos.

![Arquitectura](diagramas/arquitectura.png)

## La idea en 30 segundos

- **OmniRoute** es una puerta de enlace local: conecta proveedores (OpenRouter, Groq, Google AI Studio, NVIDIA), expone un endpoint compatible con OpenAI en `http://localhost:20128/v1` y salta automáticamente al siguiente proveedor cuando uno agota su cuota gratuita.
- **Open WebUI** es la ventana de chat: guarda la conversación en tu propia computadora y permite cambiar de modelo a mitad del mismo hilo sin perder el historial.

El historial vive en tu disco. En cada mensaje se vuelve a enviar al modelo que responda, así que el modelo nuevo continúa donde el anterior se quedó.

## Qué incluye esta guía

- Requisitos y verificación previa en Windows (terminal CMD/PowerShell, `uv`, puertos, antivirus/firewall, espacio y red).
- Instalación paso a paso con comandos listos para copiar y pegar, y qué debes ver en cada paso.
- Activación de OpenRouter solo con modelos `:free`, clave API local, conexión del endpoint y prueba de cambio de modelo sin perder el hilo.
- Cómo agregar más proveedores gratuitos y armar combos con fallback.
- Uso diario, respaldo y restauración de chats, actualización y desinstalación limpia.
- Seguridad: localhost only, cuentas web ≠ API, riesgo de baneo al juntar cuentas, límites gratuitos y datos que nunca deben entrar a modelos en la nube.
- Fallas comunes con solución y checklists de verificación y de problemas.

👉 **[Leer la guía completa](GUIA.md)**

## Arranque rápido (resumen)

1. Arranca OmniRoute y abre su panel:

   ```bat
   omniroute
   ```

2. En el panel (`http://localhost:20128`), activa un proveedor gratuito (solo modelos `:free`) y crea una clave API local.
3. Arranca Open WebUI en CMD:

   ```bat
   mkdir %USERPROFILE%\open-webui-data 2>nul
   cd /d %USERPROFILE%
   set DATA_DIR=%USERPROFILE%\open-webui-data
   uvx --python 3.12 open-webui@latest serve --host 127.0.0.1 --port 8080
   ```

4. Abre `http://localhost:8080`, crea tu cuenta local y conecta la API de OpenAI a `http://localhost:20128/v1` con tu clave local de OmniRoute.

El detalle completo, con verificaciones y cuidados, está en la [guía](GUIA.md). No te saltes la sección de seguridad.

## Advertencias importantes

- Las cuentas gratuitas web de ChatGPT, Claude o Kimi **no** son créditos de API. Lo seguro es usar claves API de niveles gratuitos oficiales.
- Juntar muchas cuentas para repartir créditos puede violar los términos de cada servicio y arriesgar baneo.
- Mantén todo en **localhost**: no expongas los puertos 20128 ni 8080 a internet.
- Ninguna clave API debe aparecer en chats, capturas ni repositorios. El `.gitignore` de este repo excluye archivos de claves y datos, pero la primera defensa eres tú.
- Los modelos gratuitos corren en la nube: no envíes datos personales ni confidenciales.

## Estructura del repositorio

```text
.
├── README.md        # Este archivo
├── GUIA.md          # Guía exhaustiva paso a paso
├── diagramas/       # Diagramas genéricos de la guía (sin datos personales)
├── LICENSE          # Licencia MIT
└── .gitignore       # Excluye claves, datos y respaldos
```

## Fuentes

- Open WebUI, Quick Start: https://docs.openwebui.com/getting-started/quick-start
- OmniRoute (paquete npm `omniroute`): endpoint compatible con OpenAI en `localhost:20128/v1`, combos y fallback.

## Licencia

MIT. Ver [LICENSE](LICENSE). Esta guía es documentación independiente; OmniRoute y Open WebUI son proyectos de sus respectivos autores y se rigen por sus propias licencias.

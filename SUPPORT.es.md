[English](SUPPORT.md) | [Português (Brasil)](SUPPORT.pt-BR.md) | Español | [Русский](SUPPORT.ru.md) | [简体中文](SUPPORT.zh-CN.md)

# Soporte

Responsable: Produtora MaxVision, São Paulo/Brasil.

Esta es una traducción al español de SUPPORT.md. Los mensajes de la aplicación citados entre comillas se reproducen tal como los muestra la app; pueden estar en portugués, inglés o español según el idioma del dispositivo o del anfitrión en Windows (consulta la nota de idiomas en el [README](README.es.md)).

## Instalación y preguntas

Lee primero el [README](README.es.md), incluidas las indicaciones sobre SmartScreen, Gatekeeper, el emparejamiento y las sumas de comprobación.

- Para una pregunta que no sea sensible, usa [Discussions](https://github.com/produtoramaxvision/DeckTech/discussions).
- Para un defecto reproducible, abre el [formulario de informe de errores](https://github.com/produtoramaxvision/DeckTech/issues/new?template=bug_report.yml).
- Para una idea, usa la categoría [Ideas](https://github.com/produtoramaxvision/DeckTech/discussions/categories/ideas).
- Para contacto directo, escribe a [contato@decktech.com.br](mailto:contato@decktech.com.br).
- Para vulnerabilidades, sigue [SECURITY.es.md](SECURITY.es.md); nunca publiques el informe.

Indica la versión y la plataforma. Antes de adjuntar registros o capturas de pantalla, oculta los códigos de acceso, las direcciones IP, los nombres de usuario, las rutas personales y otros datos sensibles. El soporte es comunitario y no tiene un SLA garantizado.

## Solución de problemas

- **Código de acceso rechazado o bloqueado.** Si el deck muestra "Demasiados intentos — espera {s} s.", el anfitrión ha bloqueado temporalmente tu dispositivo tras 5 códigos incorrectos, y {s} es el tiempo restante en segundos. El bloqueo empieza en 60 segundos y se duplica con cada bloqueo consecutivo (60 s, 2 min, 4 min... hasta 1 h); probar desde otro dispositivo de la misma red evita ese bloqueo concreto (cada dispositivo tiene el suyo), pero no el global: 5 dispositivos DISTINTOS que fallen el código en un plazo de 2 horas provocan un bloqueo de 30 minutos para los nuevos inicios de sesión desde cualquier dispositivo (que se duplica hasta 24 h con cada nuevo disparo; los intentos repetidos desde el MISMO dispositivo nunca cuentan más de una vez), y durante ese tiempo se rechaza incluso el código de acceso correcto. Espera el tiempo indicado y comprueba el código de acceso en la pestaña **Conectar** del anfitrión. Si aparece "Código incorrecto.", introduce el código de acceso actual que muestra el anfitrión.
- **Puerto HTTPS en uso.** En **Windows** con idioma de visualización en español el anfitrión muestra "El HTTPS de la app de Android no pudo iniciar porque el puerto {port} ya está en uso. Cierra la otra aplicación que usa ese puerto e inténtalo de nuevo." En **macOS** con español elegido en la app el anfitrión muestra "No se pudo iniciar el HTTPS de la app de Android porque el puerto {port} ya está en uso. Cierra la otra app que usa ese puerto e inténtalo de nuevo." Cierra la otra aplicación que usa el puerto indicado y reinicia DeckTech. El acceso desde el navegador sigue funcionando por HTTP en una red de confianza.
- **Certificado cambiado.** Si la app de Android muestra "El certificado de la computadora cambió" y "La conexión se bloqueó porque el certificado cambió.", compara el nuevo código con el **Código de seguridad** de la pestaña **Conectar** del anfitrión. Toca **Reemplazar tras comprobar** solo si los códigos coinciden.
- **Emparejamiento rechazado por estar en otra red.** Si la pestaña **Conectar** del anfitrión muestra "Esta computadora no tiene una dirección de red local disponible para la app de Android — comprueba que la computadora y el celular estén en la misma red local (Wi-Fi o Ethernet, no una VPN).", el equipo no tiene una dirección de red local (LAN) que ofrecer a la app de Android; conéctalo al mismo Wi-Fi o Ethernet que el teléfono (no a una VPN) y vuelve a cargar la pestaña. Si, en cambio, el teléfono muestra "Este enlace de vinculación apunta a una dirección fuera de tu red local o de Tailscale, por eso se ignoró por seguridad. DeckTech solo vincula dentro de la LAN o de Tailscale.", el enlace de emparejamiento que usaste apunta a una dirección fuera de la LAN o de la Tailscale de esta instalación; genera un nuevo código QR o código en la pestaña **Conectar** del equipo con el que realmente quieres emparejar, en la misma red que el teléfono.
- **Aviso al abrir un enlace de emparejamiento fuera de la app.** Si el teléfono pide confirmación con un mensaje que incluye "Este enlace se abrió fuera de la app (cámara, navegador u otra app) — solo continúa si lo abriste o lo escaneaste tú, ahora mismo, desde tu computadora.", confirma solo si eres tú quien acaba de escanear o abrir ese código QR o enlace, en tu propio equipo; en caso contrario, toca cancelar (el botón de cancelar ya está seleccionado por defecto).
- **Pantalla del contrato de licencia (EULA) en el primer inicio.** Windows, macOS y Android piden que aceptes el contrato de licencia antes del primer uso. En Windows, debes marcar la casilla de aceptación para habilitar el botón de aceptar; rechazar cierra la aplicación. El texto jurídicamente vinculante es el [EULA.md](EULA.md) en portugués, que prevalece; se ofrece una [traducción al inglés](EULA.en.md) por comodidad.
- **Dónde están tus datos.** En Windows, en `%LOCALAPPDATA%\DeckTech`; se conservan al desinstalar, a menos que marques **Remover também os dados do usuário** (el desinstalador está en portugués). En macOS, en `~/Library/Application Support/DeckTech`.

## Apoya el proyecto

Para aportes voluntarios, patrocinios, alianzas o contratar al estudio,
consulta [Apoya el proyecto](SUPPORT_THE_PROJECT.es.md). Son asuntos separados
del soporte técnico; no necesitas aportar dinero para pedir ayuda.

## OBS Studio

Para configurar OBS o resolver una contraseña incorrecta, un servidor desactivado o un puerto distinto de 4455, consulta [OBS Studio en el README](README.es.md#obs-studio). No adjuntes nunca tu contraseña de OBS ni la información de conexión a una solicitud de soporte.

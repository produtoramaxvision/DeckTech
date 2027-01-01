[English](SECURITY.md) | [Português (Brasil)](SECURITY.pt-BR.md) | Español

# Política de seguridad

Esta página es una traducción al español de la política de seguridad. Los textos de referencia son los redactados en [inglés](SECURITY.md) y [portugués (Brasil)](SECURITY.pt-BR.md).

Responsable: Produtora MaxVision · São Paulo/Brasil.

## Versiones admitidas

| Versión | Admitida |
| --- | --- |
| 0.1.4 | Sí |
| 0.1.3 | No |
| 0.1.2 | No |
| 0.1.1 | No |
| 0.1.0 | No |
| < 0.1.0 | No |

Solo la versión publicada como [última release](https://github.com/produtoramaxvision/DeckTech/releases/latest) recibe correcciones de seguridad. Las versiones anteriores no están admitidas.

## Cómo informar una vulnerabilidad

No abras un Issue ni una Discussion pública. Entra en [Security > Advisories](https://github.com/produtoramaxvision/DeckTech/security/advisories/new) y usa el botón **Report a vulnerability** (informe privado de vulnerabilidad de GitHub).

Si no tienes una cuenta de GitHub, envía el informe a [security@decktech.com.br](mailto:security@decktech.com.br) e indica que el mensaje trata un asunto de seguridad. El informe debe seguir siendo privado.

Incluye la versión, la plataforma, el impacto, los pasos mínimos para reproducir y, si puedes, una corrección sugerida. Elimina códigos de acceso, tokens, claves, datos personales y detalles de instalaciones reales. Los mantenedores harán el triaje por el canal privado utilizado; no se garantiza un plazo de respuesta.

## Endurecimiento del servidor local

El servidor del host solo acepta solicitudes cuyo encabezado `Host` sea `localhost` o una dirección IP de esta máquina. Cuando el encabezado `Origin` está presente, el servidor rechaza cambios de estado si el esquema, el host y el puerto no coinciden con el origen de la propia solicitud; los clientes nativos pueden omitir `Origin`, sin que eso dispense la autenticación. Esto impide que una página web use un nombre DNS controlado para alcanzar el servidor local (DNS rebinding). El código de acceso sigue siendo el control de acceso; este endurecimiento no sustituye una red local de confianza en el flujo HTTP del navegador y de la PWA.

## Alcance del emparejamiento

La app de Android solo acepta un enlace de emparejamiento (`decktech://pair`) cuyo host sea una dirección IPv4 de red privada (RFC 1918: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16), una dirección del rango de Tailscale (100.64.0.0/10) o un nombre `.local`; cualquier otra dirección se rechaza, aunque el enlace esté bien formado — DeckTech nunca empareja por internet. La app comprueba el rango de la dirección, no si pertenece a un equipo concreto: el código de seguridad y el código de acceso aún deben coincidir con el equipo que quieres emparejar. Al anunciarse para emparejar, Windows y macOS prefieren siempre una dirección de red privada cuando el equipo tiene más de una, y muestran un aviso en la pantalla Conectar cuando ninguna está disponible, en lugar de ofrecer un código QR que la app de Android rechazaría de todos modos. Un enlace de emparejamiento abierto fuera de la propia app (cámara, navegador u otra app) exige confirmación explícita, con el host y el puerto destacados y el botón de cancelar enfocado por defecto; el único enlace aceptado sin ese diálogo es uno idéntico a la conexión que la app ya tiene guardada.

## Bloqueo del código de acceso y permisos de Electron

El inicio de sesión con código de acceso está protegido contra fuerza bruta: 5 fallos desde la misma dirección bloquean esa dirección durante 60 segundos, duplicándose con cada bloqueo consecutivo hasta 1 h; un límite global bloquea nuevos inicios de sesión con código de acceso desde cualquier dirección durante 30 minutos tras 5 direcciones DISTINTAS que fallen en un plazo de 2 horas (los fallos repetidos desde la misma dirección no cuentan más de una vez — un único cliente problemático nunca dispara el bloqueo global por sí solo), duplicándose hasta 24 h con cada nuevo disparo (los dispositivos ya conectados siguen funcionando). Incluso el código de acceso correcto se rechaza mientras uno de estos bloqueos esté activo, y la respuesta indica cuánto tiempo queda. En la app de Windows (Electron), cualquier solicitud de permiso del navegador integrado (cámara, notificaciones, geolocalización, etc.) se deniega por defecto desde antes de que se abra la primera ventana (incluida la pantalla del contrato de licencia), como defensa en profundidad — la interfaz hoy no solicita ninguna.

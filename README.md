# Animal Move · FitLog

Diario de entrenamiento (rutinas, biblioteca de movimientos Animal Move, progreso y videos).
Es una sola página (`index.html`) publicada en Firebase Hosting, con inicio de sesión de Firebase
y los datos en Firestore (`users/{uid}`).

## Cómo guarda los datos
- Todo se guarda primero en el teléfono, así que funciona sin internet.
- Después se sube a la nube **mezclándose** con lo que ya hay. Si usas el celular y la computadora,
  no se pisan: cada rutina, movimiento o video lleva su fecha de cambio y gana la más reciente.
- Los borrados se recuerdan 180 días para que no "revivan" desde otro dispositivo.
- Si no hay internet, arriba aparece **⚠ pendiente** y se sube solo al reconectar.
- La pestaña **Datos** muestra cuánto del límite de 1 MB de la nube estás usando.

## Archivos
| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest`, `icons/` | Para instalarla en el teléfono como app |
| `sw.js` | Permite abrirla sin internet |
| `firestore.rules` | Seguridad: cada persona solo ve sus propios datos |
| `firebase.json` | Configuración de publicación |

## Publicación automática
Cada cambio que se sube a la rama `main` en GitHub se publica solo en
<https://fitlog-julio.web.app> en uno o dos minutos (pestaña **Actions** de GitHub).
Las reglas de seguridad (`firestore.rules`) no se publican solas: si cambian, usa los pasos de abajo.

## Publicar a mano (también publica las reglas de seguridad)
La forma más fácil, sin instalar nada:

1. Entra a <https://shell.cloud.google.com> con la misma cuenta de Google de Firebase.
2. Pega estos comandos (uno por uno):
   ```bash
   git clone https://github.com/osorniojuliocesar3-bit/fitlog.git
   cd fitlog
   firebase login --no-localhost
   firebase deploy --project fitlog-julio
   ```
3. La próxima vez basta con:
   ```bash
   cd fitlog && git pull && firebase deploy --project fitlog-julio
   ```

`firebase deploy` publica la página **y** las reglas de seguridad de `firestore.rules`.

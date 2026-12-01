# Tomas a tiempo

PWA de recordatorio de medicinas según la receta del médico, sin datos personales.

**App publicada:** https://willyyago.github.io/tomas-a-tiempo/
**Enlace para médicos:** https://willyyago.github.io/tomas-a-tiempo/?medico (las familias no ven la sección de médicos)

- **Médico:** activa su cuenta con un código de licencia personal (firmado y con fecha de vencimiento) y crea el plan (medicina, dosis, cada cuántas horas, días, indicaciones) y lo envía a la familia por WhatsApp.
- **Familia:** abre el enlace, indica la hora de la primera toma y recibe la agenda, la alarma y los eventos de calendario.

La app no pide nombres ni datos del paciente; el plan se guarda solo en el navegador del teléfono.
No reemplaza la receta ni la consulta médica. Emergencias: 911 (ECU 911).

Al publicar cambios en `index.html`, subir también la versión de caché en `sw.js` (`tomas-v1` → `tomas-v2`…).

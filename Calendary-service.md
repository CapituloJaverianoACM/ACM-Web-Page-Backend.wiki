The calendar service is a service that aims to present in a calendar all the events and moments of interest for the entire ACM Xaverian Chapter community.

# Data model

| Nombre del Atributo ❕ | Tipo de Dato 👀 | Descripción 📝 |
| --- | --- | --- |
| id | UUID | Identificador único de cada evento al interior del servicio. (Visible unicamente para el equipo de desarrolladores) |
| summary | string | Título en la visualización del evento. Debe ser llamativo y describir brevemente la razón del mismo. i.e. “Taller Preparación EDD - Parcial 1” |
| description | string (Opcional) | Descripción del evento en un párrafo. Orientar el atríbuto hacía una breve invitación al evento. ”De parte de ACM Javeriana te invitamos a participar de…” |
| start | timezone : string “Continente/Geolocalización” | Asignar la fecha de inicio del evento.|
| end | timezone : string “Continente/Geolocalización” | Asignar la fecha de fin del evento.|
| location | string (Opcional) | En caso tal de que el evento se lleve a cabo de manera presencial y el aforo no sea un limitante, se busca que el usuario o persona interesada pueda encontrar la información del sitio en la página web y asistir al evento 😀|
| link_form | string (Hipervínculo) | La idea es que para el momento en que la página web se encuentre en funcionamiento, cada evento cuente con un formulario de inscripción si así se requiere y el aforo es limitado. De esta manera, se busca que el proceso para inscripción a actividades del grupo se realicé de un único modo (Formularios); eliminando de esta forma un sinnúmero de correos en la bandeja y trayendo cómo valor agregado que el enlace se encuentre a la mano en la página. Esto, adicional a los métodos usuales de difusión (Carrera, medio, redes sociales).|
| joining_link | string (Opcional e hipervínculo a MS Teams) | En caso tal de que el evento se lleve a cabo de manera virtual (Normalmente no existe limite de aforo), se extiende la posibilidad de que el enlace a la reunión se encuentre en la página web. |
| assigned_people | [ ] string * | A discusión por parte del grupo 🫡 Cómo cada actividad de ACM tiene unos miembros asignados cómo responsables en el desarrollo de la misma. Se plantea que sean visibles las direcciones de correo electrónico de las personas encargadas; de este modo, en caso de que los participantes tengan alguna duda de acuerdo con el contenido y/o quieran indagar sobre el tema, puedan dirigirse directamente a los expertos en el tema Esto entra en conflicto, no estoy seguro si plantearlo cómo un campo de los eventos en la página. Actualmente se utiliza el correo electrónico para atender dudas del material. Sin embargo, algunos estudiantes escriben al DM de Teams. |

# Endpoints
# Carta de Reyes: "El móvil robado a Papá Noel"

Proyecto personal: una carta de Reyes jugable en una sola página web estática (index.html + assets/). La verá mi familia (hermanos, padres) en el móvil.

## Concepto
- Mi hermano (yo) le ha robado el móvil a Papá Noel porque no sabe si se ha portado bien, y monta su carta en un chat tipo WhatsApp dentro de ese móvil.
- Quien lee elige entre 3 respuestas en cada paso y yo contesto según lo que elija (diálogo ramificado, no mensajes fijos).
- Los regalos salen de uno en uno, del más caro al más barato. El primero sale gratis; para desbloquear cada siguiente hay que superar un minijuego (atrapar regalos, pulsar rápido, quiz sobre mí, memory).
- Barra "Papá Noel rastreando su móvil" que sube; batería que baja; al final Papá Noel recupera el móvil.
- Cada regalo: tarjeta con enlaces, versión barata y botón "Me lo pido" (enlace wa.me).

## Lo que quiero mejorar
- Reescribir todos los diálogos con mi versión (el guion está en mi Doc de Claude: https://claude.ai/artifact/NkCAcrD3MBe1rTDgc4mq9k — te pegaré mis versiones o las guardaré aquí en guion.md).
- Meter mis fotos hechas con IA (carpeta assets/): avatar del chat (assets/avatar.png ya puesto), foto por regalo, foto final "pillado por Papá Noel".
- Capturas y cosas graciosas: GPS falso de Papá Noel acercándose a Almería, notificaciones falsas que caen en mitad del chat (Rudolph, Mamá Noel…), llamadas entrantes de Papá Noel que hay que rechazar, etc.
- Que se vea muy pro en móvil. Sin frameworks salvo que aporten algo; sigue siendo estático.

## Publicar
Hosting gratuito. Preferencia: GitHub Pages (repo público `carta-reyes`, rama main, carpeta raíz) usando `gh`. Alternativa sin cuenta: Netlify Drop (arrastrar la carpeta a https://app.netlify.com/drop).
Antes de publicar: probar en local (`python -m http.server`) y revisar que todos los enlaces funcionan.
Ojo: la URL será pública y lleva fotos mías.

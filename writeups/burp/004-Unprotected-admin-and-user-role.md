# Unprotected admin functionality | Unprotected admin functionality with unpredictable URL | User role controlled by request parameter


**Fecha:** 15/12/2026
**Plataforma:** PortSwigger
**Dificultad:** easy

## Objetivo
Acceder a las funcionalidades de admin
## Herramientas
Burp, navegador (ctrl + u, inspeccionar elemento)

## Pasos
1. Unprotected admin functionality. Primeramente inspeccionar elemento y ctrl + u, no encontré nada relevante y estaba un + poco trabado
   y la IA me dio una pista acerca de inspeccionar /robots.txt
2. en robots.txt ya venía la respuesta directa. Lo relevante es que ya adopté la metodología de siempre inspeccionar elemento en busca de
   cosas obvias como admin o sitemap.xml, de aquí rescato la ida a futuro para mi primer script propio en que puedo automatizar esta
   búsqueda manual para ver cosas como robots o sitemap, aleatorizar los pats /, intervalos de tiempo, todo para, aunque se almacene mi IP
   pase como algo normal, así puedo automatizar escaneos pero haciéndolos menos agresivos
1. Unprotected admin functionality with unpredictable URL. Repetí mi metodología personal y en el código encontré un path /directo a la
   terminal de admin, así fácil borré el perfil del pobre Carlos. Este es oficialmente mi primer laboratorio resuelto absolutamente por mi,
   sin ayuda de IA ni googlear, solo yo explorando, lo atribuyo a la adquisición de experiencia y sobre todo una metodología personal
1. User role controlled by request parameter. Aquí usé la pista del mismo laboratorio y de Claude (que me hizo un roadmap para todo
   diciembre, en checar las cookies
2. Era obvio que Admin estaba como false, y que había que cambiarlo a true, pero tuve problemas porque cada vez que cambiaba a true al
   responder la solicitud POST de la web, la solicitud GET se me regresaba de nuevo con false, y yo como me salía de burp, me aparecía
   que debía de logearme como admin. Entonces debía de poner true como hasta 6 veces para lograr resolver el laboratorio. Revisé videos
   de YT y veía que solo ponían una vez true y lo lograban, incluso en el mismo tutorial de Burp, en mi caso fue un poco más tardado
   solamente

## Evidencia
Unprotected admin functionality: en /robots.txt sale Disallow: /administrator-panel
Unprotected admin functionality with unpredictable URL:    adminPanelTag.setAttribute('href', '/admin-0r847c')
User role controlled by request parameter: se había que poner true en el apartado de Admin=false

## Causa raíz
Ocultar algo no es lo mismo que bloquear algo
## Cómo se corrige
No depender de ocultar algo en el navegador para que se oculte, pues con explotación es posible encontrar la puerta trasera. Mejor bloquear o solicitar acceso a la información sensible
## Qué aprendí
Ya pude resolver un laboratorio por mi cuenta por primera vez, y estoy planeando la estructura que tendrá mi script. Estos 4 laboratorios
son para ver las vulnerabilidades de escalar privilegios como administrador de distintas maneras (completar con la explicación de causa
raíz y como se corrige

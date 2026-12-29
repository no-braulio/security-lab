# Lab: Basic SSRF against the local server

**Fecha:** 23/12/2026
**Plataforma:** Burp Suite
**Dificultad:** Ez
## Objetivo
Comprender el fundamento del ataque SSRF (Server-Side Request Forgery o falsificación de solicitudes del lado del servidor)
## Herramientas
Burp Suite
## Pasos
1. Explorar la web para ver como solicita o manda información
2. Al acceder a /admin, nos marca que no solos admin, así que con Burp, exploramos si es como el laboratorio de las cookies, para ver si un simple parámetro de true o false nos da acceso
3. No hay nada más que stockApi, que nos da la pista de que la página obtiene su información de otro lugar, no del servidor, y esa stockApi se puede modificar PENDIENTE CORREGIR ESTE PÁRRAFO
4. Con Burp, accedemos al panel de admin, en que vemos la opción de borrar a Carlos, pero la vemos como código (o renderizada dentro de Burp), no en la página web, por lo que al ver el código, copiamos y pegamos el código con que se elimina a carlos
5. No se ve nada en la web, por lo que volvemos a ingresar http://localhost/admin para ver si sigue ahí Carlos, y no, ya no aparece, por lo que borramos a carlos  
## Evidencia
Se extrea http://localhost/admin/delete?username=carlos de meter http://localhost/admin em stockAPI
## Causa raíz
PENDIENTE
## Cómo se corrige
PENDIENTE
## Qué aprendí
Se puede manipular de donde se extrae información de un sitio web y jugar con las secciones de /admin, incluso si no son accesibles desde el navegador

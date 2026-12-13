# OWASP Juice Shop

**Fecha:** 07/12/2026
**Plataforma:** Juice Shop
**Dificultad:** Easy
## Objetivo
Abrir Score Board
## Herramientas
Ubuntu para correr la página localmente
## Pasos
1. Secuencialmente: sudo apt install docker.io, sudo systemctl start docker, sudo docker run -d -p 3000:3000 bkimminich/juice-shop. Abre http://localhost:3000 y
2. Exploré con inspeccionar elementos probando distintas combinaciones, al final con ayuda de la IA me fue diciendo que habría de buscar información relevante y lo que encontré fue una parte donde se enseña los distintos caminos que había (/score-board, /login, etc). Probé score board y funcionó
## Evidencia
El mismo scoreboard me marca que ya completé ese reto, además de otro que realicé por accidente (poner '-- en la opción de logearte poniendo un correo que vi en los comentarios de la página que decía ser el admin)
## Causa raíz
Lo único vulnerable es dejar los directorios expuestos para que se puedan ver, esos de todos modos con un ataque de diccionario se podría ir forzando, pero si está oculto de primeras, entonces también debería de ocultarse en el código
## Cómo se corrige
ESTO QUEDA PENDIENTE AÚN NO LO HAGO, quiero pensar que tengo que modificar el código para hacerlo seguro el acceso al scoreboard, o corregir que no se encuentre si es quiero que aparezca.

## Qué aprendí
El código .js de las páginas web puede dar muchísima información pero aún no logro identificar información relevante del código sin la ayuda de la IA.

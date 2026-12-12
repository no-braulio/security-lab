# Reflected XSS into HTML context with nothing encoded and Stored XSS into HTML context with nothing encoded

**Fecha:** 12/12/2026
**Plataforma:** Burp Suite
**Dificultad:** Ez
## Objetivo
Ver los distintos tipos de ataques XSS y sus implicaciones
## Herramientas
Burp Suite, navegador
## Pasos
1. Para Reflected XSS, en la barra de búsqueda traté de ingresar texto como '--, "Texto", pero no sucedía nada relevante
2. Como no pasaba nada, me ayudé de la IA y me dijo que para llamar una instrucción Java, había que poner <script> Texto </script>, así, en un espacio donde se espera haya HTML, se le pide una instrucción en Java
3. Al ingresar, se te marca error y no carga la página 
1. Para Stored XSS, en la barra de poner comentarios lo que hice fue introducir texto y con Burp interceptar la solicitus. Vi que era POST
2. Si lo modificaba con Burp realmente no pasaba nada. Así que usé mi vieja confiable ctrl + U y exploré el html
3. Mi comentario ahora estaba ahí, insertado en el código HTML
## Evidencia
Ambos resueltos, así dice Burp
## Causa raíz
Para ambos es que en apartados donde se espera texto plano, insertar una solicitud Java
## Cómo se corrige
Evitando que el texto se inserte en el código y mejor haciendo que el texto sea de consulta y limitando ciertos caracteres como <>

## Qué aprendí
Primeramente, que me falta muchísimo aprendizaje HTML, pero ya soy mas consciente de las estructuras, que h1 es para el título, y puedes
ir bajando h2, h3, etc, y que p es para párrafos, o que script le indica a la página que lo siguiente se debe de ejecutar como java. También que es importante limitar las interacciones del usuario y armonizar de cierta manera el texto que ingresa, haciendo que si o si sea html, indistintamente lo que escriba

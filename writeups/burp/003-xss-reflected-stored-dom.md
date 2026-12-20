# Reflected XSS into HTML context with nothing encoded and Stored XSS into HTML context with nothing encoded and DOM XSS in document.write sink using source location.search

**Fecha:** 12/12/2026
**Plataforma:** Burp Suite
**Dificultad:** Ez
## Objetivo
Ver los distintos tipos de ataques XSS y sus implicaciones
## Herramientas
Burp Suite, navegador
## Pasos
1. Para Reflected XSS, en la barra de búsqueda traté de ingresar texto como '--, "Texto", pero no sucedía nada relevante
2. Como no pasaba nada, me ayudé de la IA y me dijo que para llamar una instrucción JavaScript, había que poner <script> Texto </script>, así, en un espacio donde se espera haya HTML, se le pide una instrucción en JavaScript
3. Al ingresar, se te marca error y no carga la página
  
1. Para Stored XSS, en la barra de poner comentarios lo que hice fue introducir texto y con Burp interceptar la solicitus. Vi que era POST
2. Si lo modificaba con Burp realmente no pasaba nada. Así que usé mi vieja confiable ctrl + U y exploré el html
3. Mi comentario ahora estaba ahí, insertado en el código HTML
   
1. Para DOM-XSS, se exploró la barra de búsqueda, ingresando texto aleatorio como "internet", noté que el texto, al darle en inspeccionar elemento, se insertaba el texto en img src
2. Estuve intentando infinidad de cosas, como <script></script>, internet#--, ingresar mi propio img src, añadir alert(1), pues al final, pusiera lo que pusiera, se ingresaba al código
3. Me ayudé de la IA, y me recomendó vuscar la forma de ingresar mi texto fuera de img src, y que escribiera => a ver que pasaba, y así, vi que cerrabas img src, así que después podías ingresar lo que sea, que escribí el ya clásico <script>alert(1)</script> para resolver el laboratorio
4. Ya extra, vi que puedes añadir cualquier cosa a la página, yo añadí <p>Has sido hackeado</p> pero realmente la posibilidad es infinita aquí
## Evidencia
Ambos resueltos, así dice Burp
## Causa raíz
Para ambos es que en apartados donde se espera texto plano, insertar una solicitud JavaScript
## Cómo se corrige
Evitando que el texto se inserte en el código y mejor haciendo que el texto sea de consulta y limitando ciertos caracteres como <>

## Qué aprendí
Primeramente, que me falta muchísimo aprendizaje HTML, pero ya soy mas consciente de las estructuras, que h1 es para el título, y puedes
ir bajando h2, h3, etc, y que p es para párrafos, o que script le indica a la página que lo siguiente se debe de ejecutar como java. También que es importante limitar las interacciones del usuario y armonizar de cierta manera el texto que ingresa, haciendo que si o si sea html, indistintamente lo que escriba

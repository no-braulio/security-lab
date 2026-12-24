OWASP Juice Shop
Para los retos de una estrella, los enumeraré a continuación:
1. El primer reto que resolví por accidente fue de logearme en la cuenta del admin. Vi en los comentarios de una publicación dentro de la
web que había un comentario de el admin recomendaba algo, así que copié el correo del admin, puse '-- al final, una contraseña cualquiera
y me dejó logearme
2. Después me logeé con la cuenta de Bender usando el mismo principio, solo cambié el correo
Como usé indistintamente el navegador de chrome y de burp para resolver este laboratorio, hay cosas que no se me guardaron, pero las diré
(igualmente son fáciles de resolver luego)
3. Para el reto de Zero Stars, lo que hice fue meterme a dar mi feedback de la página e intercepté la solicitud. Es una solicitud POST y en
Burp se puede observar la información que se manda. En el apartado de rate, puedes interceptar y escribir las estrellas que quieras mandar.
Mandé primero 10 y la página si acepta ese feedback, así que mandé cer0 estrellas y completé este reto
4. Para el reto de Confidential Documento, al acceder a los términos y condiciones, cambia de /#/ a /ftp/, por lo que después de ftp, borré
lo que le seguía (legal.md) y accedí a una especia de espacio donde se veían muchísimos archivos, entre ellos algunos de malware
presuntamente, y uno de ellos era una orden que decía explícitamente que era un documento confidencial
5. Me parece tengo bug el reto de encontrar el aviso de privacidad, pero por ahora ya lo hice
6. <iframe src="javascript:alert(`xss`)"> este reto era sencillo, al menos por lo que ya se, pues al usar la barra de búsqueda de la tienda, se ve algo como search?q=mango, por lo que, al igual que los XSS, el texto se ingresa a la línea del código, permitiendo ingresar comandos
7. Web3 Sandbox. 23/12/2026 La pista que te da la misma página es que es igual de fácil de encontrar que el score board, así que en inspeccionar elemento se busca en main.js web3 hasta encontrar coincidencias, así como sandbox, y se encuentra /web3-sandbox, donde ya deja mandar etherium, aunque yo no logré eso pero si me marcó como resuelto el laboratorio
8. Mass Dispel. 24/12/2026 En el scoreboard se habla de que hay una función para cerrar todas las notificaciones de una, así que busqué notificaciones en el main.js y encontré un apartado en que mencionaba shiftKey (return Zp(d.closeNotification(l, n.shiftKey)), así que me puse a buscar ahora closeNotification y encontré closeNotification(t, i=!1), un valor booleano (si/no) de shiftKey que permite cerrar todo de golpe. Se va infiriendo con todas las pistas y se resuelve el reto de cerrar todas las notificaciones

# [SQL injection vulnerability allowing login bypass]

**Fecha:** 07/12/2026
**Plataforma:** Burp Suite
**Dificultad:** Easy
## Objetivo
Eludir el inicio de sesión mediante inyección SQL
## Herramientas
Burp

## Pasos
1. Probé a ingresar algunos nombres de usuario y distintas contraseñas, a ver si sucedía algo relevante. También me fijé en la
   barra de navegador a ver si sucedía algo relevante, así como interceptar las solicitudes con Burp en busca de cosas relevantes
2. Las entradas normales no marcaban nada relevante, ni siquiera si ingresabas el nombre de usuario que ya se conocía de antes, así
   que apliqué el truquito de ' para hacer que de error, y efectivamente, dio error la página, así que probé '-- para ignorar lo
   siguiente y me dejó acceder
3. Ya resuelto, seguí intentando combinaciones y vi que solo con poner el nombre del usuario correcto y '--, daba igual la contraseña,
   la página ya dejaba iniciar sesión. La verdad diría que fue más fácil que el anterior

## Evidencia
Línea de salida que prueba que funcionó: Congratulations, you solved the lab!

## Causa raíz
Me ayudé de la IA para resolver estas preguntas, y concluyo que la consulta se inserta directo como código, es decir, los datos
proporcionados por el usuario se toman como instrucción para ejecutar el código

## Cómo se corrige
La solución son consultas parametrizadas, evitando que la instrucción se ejecute directamente como código y haciendo que  sea la
entrada algo que no modifique. Igual se podría hacer que la entrada ignore ciertos valores o configurar una página de error

## Qué aprendí
Creo es fácil configurar cosas mal hechas, y si se consideran estos tipos de hackeos sencillos, se pueden evitar potenciales peligros

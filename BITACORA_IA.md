# Bitácora de IA — Prueba de JavaScript (5 funciones)

## Cómo usé la IA
Utilicé un asistente de IA como guía paso a paso porque estoy empezando en JavaScript. En lugar de copiar todo de una vez, fui resolviendo cada función una por una, probando con `node --test` y haciendo commits pequeños por ejercicio.

## Qué le pedí a la IA
- Que me explicara cómo funcionaban los parámetros y las pruebas de `ejercicios.test.js`.
- Que me guiara función por función explicándome la lógica y la estructura de cada una (acumuladores, limpieza de texto con `normalize`, `replace` y `toLowerCase`, agrupación en objetos y validaciones paso a paso).
- Que me ayudara a identificar errores cuando fallaban las pruebas al ejecutar `node --test`.

## Qué revisé y corregí
- En **`sumarCarrito`**: simplifiqué la función dejando el ciclo `for...of` limpio sin validaciones innecesarias.
- En **`contarVocales`**: al escribirlo cometí errores de sintaxis (`'NDF'` en vez de `'NFD'`, faltó `/g,` en `replace` y `contador++` dentro del `if`); los corregí hasta pasar la prueba.
- En **`esPalindromo`**: corregí comillas (`´´` por `''`) y un error de escritura (`.koin` por `.join`).
- En **`validarCorreo`**: corregí errores de escritura (`lenght` por `length`, `returtn` por `return`) y una llave `{` faltante que cerraba la función antes de tiempo.

## Resultado final
Todas las pruebas pasaron localmente con `node --test` (`5 pass, 0 fail`).

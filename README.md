# Prueba de JavaScript — 5 funciones

Solución de las 5 funciones propuestas en la prueba técnica de JavaScript para practicante de desarrollo de software (DTI, Emprende Tu Carrera).

## Cómo ejecutar las pruebas

Requiere Node.js 18 o superior (sin dependencias externas):

```bash
node --test
```

## Cómo resolví cada ejercicio

1. **`sumarCarrito(items)`**  
   Usé una variable acumuladora `total = 0` y un ciclo `for...of` para recorrer cada producto sumando `item.precio * item.cantidad`. Si la lista viene vacía, el ciclo no se ejecuta y devuelve `0`.

2. **`contarVocales(texto)`**  
   Limpié el texto usando `.normalize('NFD')` para separar las letras de sus tildes, `.replace(/[\u0300-\u036f]/g, '')` para eliminarlas y `.toLowerCase()` para trabajar todo en minúsculas. Luego recorrí cada carácter contando los que están en `'aeiou'`.

3. **`esPalindromo(texto)`**  
   Apliqué la misma limpieza de tildes y minúsculas, eliminé los espacios con `.replace(/\s+/g, '')` y comparé el texto limpio contra su versión invertida (`split('').reverse().join('')`).

4. **`agruparPorTipo(equipos)`**  
   Creé un objeto vacío `resultado` y recorrí la lista de equipos. Cuando un `tipo` aparece por primera vez lo inicializo con un arreglo vacío `[]`, y luego agrego el `nombre` con `.push()` para mantener el orden de llegada.

5. **`validarCorreo(correo)`**  
   Apliqué validaciones paso a paso (salidas tempranas): comprobar que sea un texto no vacío, sin espacios, dividido en exactamente 2 partes al separar por `@`, con usuario y dominio no vacíos, y con un punto bien ubicado en el dominio.

## Qué aprendí

- Cómo funcionan los parámetros en JavaScript y cómo las pruebas automáticas (`node --test`) llaman a cada función con distintos datos de entrada.
- El uso de `.normalize('NFD')` junto con `.replace()` para limpiar tildes en español sin escribir condicionales largos.
- A estructurar validaciones paso a paso con salidas tempranas (`return false`) para que el código sea más fácil de leer y depurar.
- A trabajar con commits pequeños y claros por cada ejercicio y validar errores de sintaxis y nombres de propiedades (`length`, `join`, etc.).

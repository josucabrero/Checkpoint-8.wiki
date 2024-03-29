
En JavaScript, las palabras clave _async_ y _await_ trabajan juntas para simplificar y hacer más legible la escritura de código asíncrono basado en Promesas. Aquí hay una explicación de lo que hacen por nosotros:

1. **async:** Esta palabra clave se utiliza para declarar que una función devuelve una Promesa. Esto significa que la función se ejecutará de manera asíncrona y devolverá una Promesa que eventualmente será resuelta con el valor devuelto por la función.

Por ejemplo:
```
async function fetchData() {
    // Código asíncrono aquí
    return data;
}
```
2. **await:** Esta palabra clave se usa para esperar que una Promesa se resuelva antes de continuar con la ejecución del código. Dentro de una función async, await pausa la ejecución de la función hasta que la Promesa proporcionada se resuelva y devuelve el valor resuelto.

Por ejemplo:
```
async function fetchData() {
    const data = await fetchDataAsync(); // Espera a que la Promesa se resuelva
    console.log(data);
}
```
Usando _async_ y _await_ juntos, podemos escribir código asíncrono de manera más clara, similar a cómo escribiríamos código síncrono, lo que mejora la legibilidad y el mantenimiento del código. Esto es especialmente útil cuando se trabaja con múltiples llamadas asíncronas que deben ejecutarse en secuencia o en paralelo. Además, _async_ y _await_ también manejan automáticamente los errores, simplificando el manejo de excepciones en código asíncrono.
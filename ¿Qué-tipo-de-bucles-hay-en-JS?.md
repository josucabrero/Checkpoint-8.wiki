# ¿Qué tipo de bucles hay en JS?

1. **Bucle for:** El bucle for se utiliza cuando se conoce de antemano el número de iteraciones que se deben realizar. Se compone de tres partes: inicialización, condición y expresión de iteración. Por ejemplo:

`for (let i = 0; i < 5; i++) {
  console.log(i);
}`

2. **Bucle while:** El bucle while se ejecuta mientras una condición dada sea verdadera. Es útil cuando no se conoce el número exacto de iteraciones que se necesitarán. Por ejemplo:

`let i = 0;
while (i < 5) {
  console.log(i);
  i++;
}
`

3. **Bucle do...while:** Similar al bucle while, pero la condición se evalúa después de que se haya ejecutado el bloque de código, lo que garantiza que el bloque de código se ejecute al menos una vez. Por ejemplo:

`let i = 0;
do {
  console.log(i);
  i++;
} while (i < 5);
`

4. **Bucle for...in:** Se utiliza para iterar sobre las propiedades enumerables de un objeto. Por ejemplo:

`const person = {
  name: 'John',
  age: 30,
  gender: 'male'
};`

`for (let key in person) {
  console.log(key + ': ' + person[key]);
}`


5. **Bucle for...of:** Se utiliza para iterar sobre objetos iterables como Arrays, Strings, Maps, Sets, etc. Por ejemplo:

`const colors = ['red', 'green', 'blue'];`

`for (let color of colors) {
  console.log(color);
}`





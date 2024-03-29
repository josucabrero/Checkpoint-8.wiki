El operador de extensión en JavaScript (``) se utiliza en la desestructuración de objetos. Permite extraer todas las propiedades de un objeto excepto algunas específicas y asignarlas a una nueva variable. Esto es útil cuando deseas extraer la mayoría de las propiedades de un objeto, pero quieres excluir algunas de ellas.

Aquí tienes un ejemplo de cómo funciona el operador de extensión:

`const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Madrid',
  país: 'España'
};`

`const { nombre, ...info } = persona;`

`console.log(nombre); // Juan`
`console.log(info);   // { edad: 30, ciudad: 'Madrid', país: 'España' }`

En este ejemplo, el operador de extensión (...) se utiliza para extraer todas las propiedades del objeto _persona_ excepto la propiedad nombre, que se asigna a la variable _nombre_. Las demás propiedades se agrupan en un nuevo objeto llamado _info_.
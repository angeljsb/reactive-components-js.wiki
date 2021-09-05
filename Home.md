Welcome to the reactive-components-js wiki!

## Reactividad

La programación reactiva es un paradigma de programación que se ocupa de los flujos de datos y la propagación de cambios en las vistas. Este paradigma se basa en la capacidad de los "Componentes" para reaccionar a los cambios en los datos.

La unidad básica que nos ayudará a programar reactivamente en javascript son los "Componentes", que pueden ser interpretados como fragmentos de un todo en nuestra aplicación, es decir, los bloques con los que se construye la aplicación. Los componentes deben ser independientes y capaces de comunicarse entre sí, por lo que, normalmente podrán funcionar sin la presencia de otros componentes, pero al mismo tiempo pueden recibir información de otros componentes.

La implementación de los llamados "Componentes reactivos" se basa en la presencia de un "Estado" en los componentes. El "Estado" es el grupo de datos que condiciona la vista de los componente, y al que la vista debe reaccionar cada vez que sean cambiados. Esa reacción es la que vuelve reactivos a nuestros componentes.

## Cómo crear tus propios componentes

La librería Reactive Components te permite crear componentes reactivos a partir de "Plantillas". 
Una plantilla es una función que crea la vista dependiendo del estado actual.

```javascript
const html = Reactive.fromHTML;
function template(component){
  const { enabled } = component.state;
  return html(`<button ${enabled ? "" : "disabled"}>Hola Mundo</button>`);
}
```

Leyendo el codigo por linea tenemos que:
- Reactive.fromHTML: Función proveída por la librería que convierte un string en un elemento html. (Es guardada en una constante "html" por comodidad)
- function template(component): Definimos la función plantilla, la cual recibirá el componente en cada renderización. Y deberá devolver el elemento html correspondiente a la vista
- component.state: Por medio de esta sentencia accedemos al estado del componente
- return html(htmlString): Creamos el string html y lo convertimos en un elemento html antes de devolverlo

Ahora, para crear componentes a partir de esta plantilla, se usa la función Reactive.createComponent de la siguiente manera:

```javascript
const ButtonHelloWorld = Reactive.createComponent({ 
  template, 
  initialState: { enabled: true }
});
```

Esto crea una clase "ButtonHelloWorld" con el cual se pueden crear componentes que sigan la plantilla:

```javascript
const button = new ButtonHelloWorld();
//button será nuestro componente reactivo!!!
```
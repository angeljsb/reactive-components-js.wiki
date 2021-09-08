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
  const { name } = component.state;
  return html(`<div>Hello ${name}</div>`);
}
```

Leyendo el codigo por linea tenemos que:
- Reactive.fromHTML: Función proveída por la librería que convierte un string en un elemento html. (Es guardada en una constante "html" por comodidad)
- function template(component): Definimos la función plantilla, la cual recibirá el componente en cada renderización. Y deberá devolver el elemento html correspondiente a la vista
- component.state: Por medio de esta sentencia accedemos al estado del componente
- return html(htmlString): Creamos el string html y lo convertimos en un elemento html antes de devolverlo

Ahora, para crear componentes a partir de esta plantilla, se usa la función Reactive.createComponent de la siguiente manera:

```javascript
const HelloWorld = Reactive.createComponent({ 
  template, 
  initialState: { name: "World!!" }
});
```

Esto crea una clase "HelloWorld" con el cual se pueden crear componentes que sigan la plantilla:

```javascript
const hello = new HelloWorld();
//hello será nuestro componente reactivo!!!
```

Por último, solo queda agregar el componente reactivo al DOM:

```javascript
window.addEventListener("DOMContentLoaded", (e) => {
  const container = document.getElementById("hello-container");
  container.appendChild(hello.get());
})
```

Suponiendo que hay un elemento del DOM con el id "hello-container", la vista de nuestro componente reactivo aparecerá dentro de ella

## El estado

El estado es, seguramente, la propiedad más importante de un componente reactivo. Es aquella que define cómo se va a ver e incluso cómo se va a comportar.

El estado puede ser accedido a través de la propiedad "state" de los componentes. Siguiendo con el ejemplo anterior, podriamos acceder al estado de nuestro componente

```javascript
console.log(hello.state);
// Expected: { name: "World!!" }
```

Pero la propiedad "state" es inmutable. Por lo cual no podemos cambiarla simplemente asignándole un valor.
Por ejemplo, el fragmento de código `hello.state = {}` lanza un error.

Entonces, ¿Cómo cambio el estado de mi componente reactivo?

Para eso existe el método `Component.setState(newState)`. Este método recibe un objeto con los nuevos estados. Las llaves que existan en el "state" pero no en el objeto "newState" no serán cambiadas. Del mismo modo, si hay llaves en el objeto newState que no existan en el state, estas serán ignoradas. El método setState solo funciona para cambiar las llaves del state que ya existen, no puede crear nuevas llaves ni borrar existentes.

En nuestro ejemplo se puede cambiar el estado de la siguiente manera.

```javascript
hello.setState({ name: "Angel" });
```

Al ejecutarse esta sentencia podremos ver que el texto de nuestro componente cambia de `Hello World!!` a `Hello Angel`.

También podemos ver lo que pasa al añadir una llave que no existe en el estado:

```javascript
hello.setState({ 
  name: "State", //El texto del componente cambia a "Hello State"
  test: "This should be ignored",
});
console.log(hello.state); //Expected { name: "State" }
```

Pero, ¿Por qué la llave "test" es ignorada y la llave "name" es afectada?

Para responder esta pregunta debemos regresar a la definición de nuestro componente con `createComponent`. Podrás ver que en el objeto de configuración pasamos un parametro `initialState` que tiene una llave "name" con valor "World!!". Desde que definimos así el componente `HelloWorld`, todas las instancias de este tipo tendrán un estado inicial con esa llave y ese valor.

```javascript
const HelloWorld = Reactive.createComponent({ 
  template, 
  initialState: { name: "World!!" } // <- La clave está en esta linea
});
```

Por lo tanto, cada componente de tipo HelloWorld tendrá un state con una única llave llamada "name"

## Añadir eventos

Una de las cosas más complicadas con las que podemos lidiar a la hora de implementar la reactividad en javascript vanilla es la escucha de eventos. Esto de debe a que, al cambiar constantemente la vista, los escucha de eventos que son añadidos a un elemento pueden perderse en cualquier momento. Debido a esto, ejecutar sentencias como `myComponent.element.addEventListener(type, listener)` o `myComponent.get().addEventListener(type, listener)` son una mala práctica.

Con esto en mente, la librería Reactive Components provee metodologías que permiten añadir a los componentes agentes de escucha que no se perderán en los siguientes renderizados. La primera de ellas es añadir los agentes de escucha en la definición del componente como uno de los parametros de configuración de `Reactive.createComponent()`.

Para ejemplificar, vamos a crear un componente similar al anterior ejemplo pero al cual se le pueda cambiar el nombre con un input.

```javascript
const html = Reactive.fromHTML;
const template = (component) => {
  const { name } = component.state;
  return html(`<div>
    <input type="text" class="name-input" value="${name}" >
    <button class="name-button">Hello ${name}</button>
  </div>`);
};

const ButtonHello = Reactive.createComponent({
  template,
  initialState: { name: "World!!" },
  events: [{
    type: "click",
    listener: function(e) {
      const newName = e.target.previousElementSibling.value;
      this.setState({ name: newName });
    },
    selector: ".name-button",
  }]
});

const button = new ButtonHello();
```
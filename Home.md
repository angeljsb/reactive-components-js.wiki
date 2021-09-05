Welcome to the reactive-components-js wiki!

## Reactividad

La programación reactiva es un paradigma de programación que se ocupa de los flujos de datos y la propagación de cambios en las vistas. Este paradigma se basa en la capacidad de los "Componentes" para reaccionar a los cambios en los datos.

La unidad básica que nos ayudará a programar reactivamente en javascript son los "Componentes", que pueden ser interpretados como fragmentos de un todo en nuestra aplicación, es decir, los bloques con los que se construye la aplicación. Los componentes deben ser independientes y capaces de comunicarse entre sí, por lo que, normalmente podrán funcionar sin la presencia de otros componentes, pero al mismo tiempo pueden recibir información de otros componentes.

La implementación de los llamados "Componentes reactivos" se basa en la presencia de un "Estado" en los componentes. El "Estado" es el grupo de datos que condiciona la vista de los componente, y al que la vista debe reaccionar cada vez que sean cambiados. Esa reacción es la que vuelve reactivos a nuestros componentes.

## Cómo crear tus propios componentes

La librería Reactive Components te permite crear componentes reactivos a partir de "Plantillas". 
Una plantilla es una función que crea la vista dependiendo del estado actual.
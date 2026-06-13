# Ejemplos de código

A continuación se muestra cómo implementar la función `agregar_tarea`
en distintos lenguajes de programación.

=== "Python"

```python
    def agregar_tarea(lista, tarea):
        lista.append(tarea)
        return lista

    tareas = []
    agregar_tarea(tareas, "Comprar pan")
    print(tareas)
```

=== "JavaScript"

```js
    function agregarTarea(lista, tarea) {
        lista.push(tarea);
        return lista;
    }

    let tareas = [];
    agregarTarea(tareas, "Comprar pan");
    console.log(tareas);
```

!!! note "Nota"
    Ambas implementaciones realizan exactamente la misma acción:
    agregar un nuevo elemento a la lista de tareas.

Regresa a la [Guía de uso](guia-de-uso.md) o al [Inicio](index.md).
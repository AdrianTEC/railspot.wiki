# Grafo Dirigido

## ¿Qué es un grafo?
## ¿Porqué lo usamos?
## ¿Cómo lo implementamos?


# Lista Enlazada

## ¿Qué es una lista enlazada?

Es una secuencia de nodos en los que cada nodo tiene un dato y una referencia al siguiente nodo. Tiene métodos para añadir, buscar y borrar datos en nodos.

## ¿Porqué lo usamos?

Permite almacenar datos de un mismo tipo en un órden especiífico, lo que permite facilitar el manejo de información.

## ¿Cómo lo implementamos?

Se crea una clase nodo que tiene un dato de cualquier tipo y una referencia al siguente nodo (llamado next). Su constructor define el dato que almacena el nodo y también tiene un método compare, que sirve para comparar strings dentro de los nodos.

```
class Nodo
  {
    data: any;
    next: Nodo;

    constructor(data) {
      this.data = data;
    }

    public compare(value:any) {
        this.data.compareTo(value);
      }
  }
```

Luego se crea una clase Lista, que contiene un nodo que contiene dónde inicia la lista (llamado head) y un número que contiene el tamaño que tiene la lista basado en el número de nodos que almacena.

El método add() le añade un nodo al final de la lista haciendo que la referencia del último nodo apunte al nodo nuevo, y el método delete() busca el valor a borrar y hace que la referencia del nodo previo salte al siguiente, haciendo que nadie le haga referencia a este.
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
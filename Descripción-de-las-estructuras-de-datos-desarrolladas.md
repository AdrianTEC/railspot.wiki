# Grafo Dirigido

## ¿Qué es un grafo?

Un grafo es un conjunto de nodos (en este caso, las estaciones) unidos por aristas (o rutas). En un grafo dirigido, un nodo se conecta con otro nodo en una sola dirección. En este caso el grafo tiene peso, o que significa que a cada ruta se le añade un valor adicional que tiene un propósito (en este caso, indica la distancia entre estaciones).

## ¿Porqué lo usamos?

Se usa para facilitar la visualización entre las estaciones de trenes en el programa, ya que las rutas son indicadas con una línea que se conecta entre dos estaciones.

## ¿Cómo lo implementamos?

Cada nodo del grafo contiene un string con el nombre de la estación, un número con las coordenadas de su ubicación y una lista que almacena las rutas. Cada ruta contiene un grafo que dice hacia dónde se dirige y un número con el peso de la ruta. El grafo contiene una lista con todos los nodos que forman parte de ella.

Añadir un nodo de grafo es fácil, simplemente se añade a la lista del grafo. Lo que tiende a ser más complejo es el método para añadir una ruta nueva. Se define su nodo inicial, su nodo final y su peso en los parmámetros, luego se busca en la lista el nodo del grafo que está al inicio de la ruta. Si lo encuentra, se le añade la ruta nueva a este nodo del grafo.

```
public addRoute(inicio:string, final, coste:number)
            {   
                var currentNode= this.nodes.lookFor(inicio);
                if(currentNode!=null)
                    {
                        var currentNodoGrafo:NodoGrafo= <NodoGrafo>currentNode.data;
                        currentNodoGrafo.getLista().add(new Route(final,coste));
                    }
            }
```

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
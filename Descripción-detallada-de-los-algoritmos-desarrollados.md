# Algoritmo Dijkstra

El algoritmo de Dijkstra es una función utilizada en grafos acíclicos dirigidos que busca la ruta que tenga el menor peso de un nodo a cualquier nodo del grafo.

La función pide un nodo de partida y un nodo meta para calcular la ruta que tengan con menor peso. Al ejecutar este algoritmo, se recorre una lista de vértices que contiene el grafo y se le asigna un 0 al vértice que sea igual vértice partida y un max_value si no lo es. Al recorrer los nodos guarda el peso en una casilla correspondiente en otra lista.

Mientras esta lista nodes sea diferente de 0, guarda las rutas del nodo de menor a mayor de acuerdo al peso y los guarda en otra lista. Luego, compara los pesos de las rutas que ha guardado tomando en cuenta el que sea menor de todos siendo este el que retorna.

El algoritmo busca los nodos que están el la ruta más ligera de la siguiente manera:

```

        let nextVertex: string = finish;
        let arrayWithVertex: string[] = [];
        while (nextVertex !== start) {

            let minWeigth: number = Number.MAX_VALUE;
            let minVertex: string = "";
            for (let i of this.vertices[nextVertex].nodes) {
                if (i.weight + this.vertices[i.nameOfVertex].weight < minWeigth) {
                    minWeigth = this.vertices[i.nameOfVertex].weight;
                    minVertex = i.nameOfVertex;
                }
            }
            arrayWithVertex.push(minVertex);
            nextVertex = minVertex;
        }
        return arrayWithVertex;

```

# Algoritmo de importación de estaciones y rutas

Para importar las estaciones y rutas en la visualización del mapa se sigue el siguiente algoritmo,
primeramente se necesita tener la información guardada de las estaciones en un archivo JSON , a continuación un ejemplo esquemático del guardado de una estación :
`

    {
        "label": "Estación de Curridabat",
        "lat":9.914817,"lng": -84.037091,
        "rutas":
          [
            {"destination":{"lat":9.945464, "lng": -84.033671}},
            {"destination":{"lat":9.929034, "lng": -84.058325}},            
          ]
    },


`

Las distintas estaciones que se muestran se contienen en un archivo.Json, el cual es importado en el código y posteriormente convertido a un array
`
import  Estaciones from 'src/app/classes/JSON_INFO/Estaciones.json'

public markers:{label:string, lat:number, lng:number}[] = Estaciones;
`
Este array está asociado a un componente HTML que genera los distintos markers en el mapa y las diferentes líneas, por lo tanto, una vez iniciada la ejecución del código este componente creará los componentes de la lista, primeramente se crean las estaciones y luego se dibuja lineas entre las coordenadas de una estación a otra.

`

  <agm-marker 
          *ngFor="let m of markers;"
                [latitude]="m.lat"
                [longitude]="m.lng"
                [iconUrl]="markerOptions">

  </agm-marker>

        <li *ngFor="let m of markers;">  <!---//DIBUJO DE LINEAS//////////////////////////////////////////////////////////////--->

            <agm-polyline  [visible]="true"  [strokeWeight]="1"  *ngFor="let dir of m.rutas">        

           
                            <!--ORIGEN-->
                            <agm-polyline-point
                            
                                [latitude]=m.lat
                                [longitude]= m.lng>
                            </agm-polyline-point>

                            <!--DESTINO-->
                            <agm-polyline-point
                                [latitude]=dir.destination.lat
                                [longitude]= dir.destination.lng>
                            </agm-polyline-point>

                    
            </agm-polyline>
        </li>
</agm-map>

`
A su vez, cuando las distintas estaciones son agregadas a nuevos nodos del grafo-
Para "recordar" el estado del grafo, este se guarda en una clase que aplica el patrón de diseño Singleton, la cual consiste en una clase de atributos estáticos de constructor privado, la cual es instanciada una única vez, por lo cual sus valores pueden ser consultados desde cualquier punto del programa.


***
 Compra de usario y registro

 ***
El usuario debe de ser capaz de realizar compras y estas de ser registradas en forma de un archivo JSON, para realizar las compras, sencillamente se le pide a usuario que seleccione un punto de entrada y otro de salida, además de la cantidad de tiquetes. Como se necesita ofrecer un descuento del 2% por cada tiquete comprado, el porcentaje total se calcula de la siguiente manera:


`
  public precio(){

    var  x = (<HTMLInputElement>document.getElementById("tiquetes")).value; //SE OBTIENE EL VALOR EN EL ENTRY
    let cantidad = Number (x);
    let precio: number = 100;    //VALOR ESTÁTICO PARA PRUEBAS, EL PRECIO ES (KILOMETROS* 25)
    let costo = cantidad*precio;
    let descuento=0;

    if (cantidad == 1)  //EL DESCUENTO SOLO SE CUENTA PARA MÁS DE UN TIQUETE
     descuento = 0;
    else if (cantidad <= 45)        //SI LA CANTIDAD ES MENOR A 45 EL DESCUENTO ES 90%
     descuento = (costo*(cantidad*0.02));
    else                            // SI ES MAYOR , SOLO APLICAR EL DESCUENTO MÁXIMO
       descuento =  costo*0.90;

    costo-=descuento;  //SE RESTA EL VALOR CORRESPONDIENTE
    document.getElementById("prueba").innerHTML = costo.toString();

  }


`
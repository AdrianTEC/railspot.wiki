
***
# Algoritmo Dijkstra
***

***
# Algoritmo de importación de estaciones y rutas
***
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



***
# Visualización de mapa, compra de usario y registro

 ***

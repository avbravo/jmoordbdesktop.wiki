# Entity

Un entity es una clase en Java que representa un documento en MongoDB/OrientDB

Anotaciones:
* @Getter/@Setter:
     Generan los métodos get/set

* @Id:
      Define el campo llave del documento.

* @DatePattern:
      Define el formato de fecha para el atributo.

* @Embedded:
      Define un documento embebido y el contenido completo sera almacenado en el documento

* @Referenced : 
      Define un documento que esta referenciado , y solo se almacena el valor del campo llave del documento relacionado.

* @Ignore:
       El atributo sera ignorado en el documento.


## Ejemplo 1: Entity simple

Para ignorar el atributo fecha que no sea almacenado en el documento utilizamos @Ignore

@Getter 

@Setter

public class Planetas {

     @Id
     private String idplaneta;

     private String planeta;

     @Ignore 

     private Date fecha;

     public Planetas() {

    }

      
}


## Controller

Planetas planetas = new Planetas("tr", "Tierra",   new Date());

planetasFacade.save(planetas);


## Genera el documento

{
        "_id" : ObjectId("587cf876a6cca92842bf2ea9"),

        "idplaneta" : "tr",

        "planeta" : "Tierra"

}



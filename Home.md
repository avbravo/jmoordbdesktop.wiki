# jmoordb
Java Mapper for MongoDB and OrientDB

Es un Framework para integrar MongoDB/OrientDB con las aplicaciones Java de una manera sencilla.

Sintaxis similiar a JPA

##Soporta Anotaciones:

@Getter/@Setter: Generan los métodos get/set

@Id: Define el campo llave del documento.

@DatePattern: Define el formato de fecha para el atributo.

@Embedded: Define un documento embebido y el contenido completo sera almacenado en el documento

@Referenced : Define un documento que esta referenciado , y solo se almacena el valor del campo llave del documento relacionado.

@Ignore: El atributo sera ignorado en el documento.

#Entity

@Getter

@Setter

public class Paises {

  @Id
  
  private String idpais;
  
  private String pais;
  
  @Embedded
  
  private Planetas planetas;
  
  @Referenced(document="Continentes",field="idcontinente)
  
  private Continentes continentes;
  
}

#Facade
Las operaciones CRUD se implementan atraves de un Facade.

   paisesFacade.save(paises);
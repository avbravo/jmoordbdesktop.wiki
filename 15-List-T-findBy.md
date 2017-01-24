# List < T > findBy

Proporciona métodos para realizar consultas y devolver una lista de objetos.

  
   public List < T > findBy(Document doc, Document... docSort)

   public List< T > findBy(String key, Object value, Document... docSort)

   public List< T > findBy(Bson filter, Document... docSort)


   Document doc representa al Documento a buscar. 
   docSort opcional Documento a ordenar. 
   String key es el nombre del atributo a buscar
   String value es el valor del atributo a buscar
   Retorna un List < T >  de todos los documentos que coincidan con el criterio


 **Busca los documentos que coincidan con siglas = cu sin ordenar**

     List< Paises > list =paisesFacade.findBy(new Document("idpais", "cu") );


**Busca los documentos que coincidan con Siglas = cu ordenado por Pais**

     List< Paises > list =paisesFacade.findBy(new Document("idpais", "cu") , new Document(“pais”,1));


**Busca en el documento embebido sin ordenar**

     List< Paises > list =paisesFacade.findBy(new Document("continentes.idcontinente", "5") );


**Busca en el documento embebido ordenado por Pais**

     List< Paises > list =paisesFacade.findBy(new Document("continentes.idcontinente", "5") , new Document(“pais”, 1));


**Busca en el documento los que la población sea mayor de 500 sin ordenar**

    List< Paises > list =paisesFacade.findBy(new Document(“poblacion”, new Document("$gt", 500) );


**Busca en el documento los que la población sea mayor de 500 ordenado por Pais**

    List< Paises > list =paisesFacade.findBy(new Document(“poblacion”, new Document("$gt", 500) ,new Document("pais",1));


**Busca en el documento los que la población sea menor de 200**

    List < Paises > list =paisesFacade.findBy(new Document(“poblacion”, new Document("$lt", 200) );


**Busca en el documento los que la población sea igual a 800**

    List< Paises > list =paisesFacade.findBy(new Document("poblacion", new Document("$eq", 800) );



**Buscar embebidos**

  Se especifica coleccion.atributo

  List< Paises > list =paisesFacade.findBy(new Document("continentes.continente", "Tierra"));


**Buscar referenciados**

     List< Paises > list =paisesFacade.findBy(new Document("idcontinente","am");

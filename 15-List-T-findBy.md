# List < T > findBy

Proporciona métodos para realizar consultas y devolver una lista de objetos.

  public List< T > findBy(String key, String value, Document... docSort)
  
   public List < T > findBy(Document doc, Document... docSort)

   public List< T > findBy(String key, Date value, Document... docSort)

   public List< T > findBy(String key, Integer value, Document... docSort)

   public List< T > findBy(String key, Object value, Document... docSort)

   public List< T > findBy(Bson filter, Document... docSort)


   Document doc representa al Documento a buscar. 
   docSort opcional Documento a ordenar. 
   String key es el nombre del atributo a buscar
   String value es el valor del atributo a buscar
   Retorna un List < T >  de todos los documentos que coincidan con el criterio


 **Busca los documentos que coincidan con siglas = cu sin ordenar**

     List< Paises > list =paisesFacade.findBy(new Document("siglas", "cu") );


**Busca los documentos que coincidan con Siglas = cu ordenado por Pais**

     List< Paises > list =paisesFacade.findBy(new Document("Siglas", "cu") , new Document(“Pais”,1));


**Busca en el documento embebido sin ordenar**

     List< Paises > list =paisesFacade.findBy(new Document("Continente.Idcontinente", "5") );


**Busca en el documento embebido ordenado por Pais**

     List< Paises > list =paisesFacade.findBy(new Document("continentes.idcontinente", "5") , new Document(“Pais”, 1));


**Busca en el documento los que la población sea mayor de 500 sin ordenar**

    List< Paises > list =paisesFacade.findBy(new Document(“poblacion”, new Document("$gt", 500) );


**Busca en el documento los que la población sea mayor de 500 ordenado por Pais**

    List< Paises > list =paisesFacade.findBy(new Document(“poblacion”, new Document("$gt", 500) ,new Document("Pais",1));


**Busca en el documento los que la población sea menor de 200**

    List < Paises > list =paisesFacade.findBy(new Document(“poblacion”, new Document("$lt", 200) );


**Busca en el documento los que la población sea igual a 800**

    List< Paises > list =paisesFacade.findBy(new Document("poblacion", new Document("$eq", 800) );

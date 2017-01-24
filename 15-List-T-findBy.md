# List < T > findBy

Proporciona métodos para realizar consultas y devolver una lista de objetos.

  public List< T > findBy(String key, String value, Document... docSort)
  
   public List < T > findBy(Document doc, Document... docSort)

   public List< T > findBy(String key, Date value, Document... docSort)

   public List< T > findBy(String key, Integer value, Document... docSort)

   public List< T > findBy(String key, Object value, Document... docSort)

   public List< T > findBy(Bson filter, Document... docSort)

Retorna todos los documentos que coincidan con el criterio

{| class="wikitable"
! style="text-align: center;" | Ejemplo
! style="text-align: right;" | Descripcion
|-
| style="text-align: center;" | List < Paises > list = paisesFacade.findBy("Activo","si");
| style="text-align: right;" | Devuelve todos los documentos que Activo sea == si
|-

| style="text-align: center;" | List < Paises > list = paisesFacade.findBy("Activo","si",new Document("Siglas",1);
| style="text-align: right;" | Devuelve todos los documentos ordenados ascendentemente mientras que activo sea == 1
|}

----
= Parametros =

==  public List< T > findBy(String key, Date value, Document... docSort) ==


== public List< T > findBy(String key, Integer value, Document... docSort)  ==


== public List< T > findBy(String key, Object value, Document... docSort) ==


----
= Buscar por cualquier atributo mediante un Documento =
== List< T > findBy(Document doc, Document... docSort) ==

 Document doc representa al Documento a buscar. docSort opcional Documento a ordenar. Retorna un List < T > 

{| class="wikitable"
!Ejemplo
! style="text-align: center;" | Descripcion
|-
| style="text-align: center;" | List< Paises > list =paisesFacade.findBy(new Document("Siglas", "cu") );
| style="text-align: right;" |Busca los documentos que coincidan con Siglas = cu  sin ordenar
|-
| style="text-align: center;" |List< Paises > list =paisesFacade.findBy(new Document("Siglas", "cu") , new Document(“Pais”,1));
| style="text-align: right;" |Busca los documentos que coincidan con Siglas = cu ordenado por Pais

|-
| style="text-align: center;" | List< Paises > list =paisesFacade.findBy(new Document("Continente.Idcontinente", "5") );
| style="text-align: right;" | Busca en el documento embebido sin ordenar
|-
| style="text-align: center;" | List< Paises > list =paisesFacade.findBy(new Document("Continente.Idcontinente", "5") , new Document(“Pais”, 1));
| style="text-align: right;" |Busca en el documento embebido ordenado por Pais

|-
| style="text-align: center;" | List< Paises > list =paisesFacade.findBy(new Document(“Poblacion”, new Document("$gt", 500) );
| style="text-align: right;" |Busca en el documento los que la población sea mayor de 500 sin ordenar
|-
| style="text-align: center;" | List< Paises > list =paisesFacade.findBy(new Document(“Poblacion”, new Document("$gt", 500) ,new Document("Pais",1));
| style="text-align: right;" |Busca en el documento los que la población sea mayor de 500 ordenado por Pais

|-
| style="text-align: center;" | List < Paises > list =paisesFacade.findBy(new Document(“Poblacion”, new Document("$lt", 200) );
| style="text-align: right;" |Busca en el documento los que la población sea menor de 200

|-
| style="text-align: center;" | List< Paises > list =paisesFacade.findBy(new Document("Poblacion", new Document("$eq", 800) );
| style="text-align: right;" |Busca en el documento los que la población sea igual a 800

|}

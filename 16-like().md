# findLike()

Funciona como el like "%s" en SQL


 public List< T > like(String key, String value, Document... docSort)


**Funciona como el like "%s" en SQL busca un Pais que inicie con pan**

List< Paises > list = paisesFacade.findLike(“Pais”, “pan”);


**Funciona como el like "%s" en SQL busca Documentos donde el campo Pais inicie por pan y ordena el resultado**

List< Paises > list = paisesFacade.findLike(“Pais”,“pan”,new Document(“Pais”,1));
# Delete
1. [Delete](#delete)
2. [Métodos](#métodos)
3. [Ejemplos](#ejemplos)

## Delete

Se utiliza para eliminar los documentos de la colección.

## Métodos
**Elimina un documento de una colección**

        public Boolean delete(String key, Object value)
       
         public Boolean delete(Document doc)

**Elimina muchos documentos de una colección**

     public Integer deleteMany(String key, Object value)

      public Integer deleteMany(Document doc)

**Elimina todos los documentos de una colección**

     public Integer deleteAll()


## Ejemplos

**Elimina un documento**
    
       paisesFacade.delete("idpais",paises.getIdpais());

**Elimina un documento**
    
        paisesFacade.delete(new Document("idpais",paises.getIdpais()));


**Elimina múltiples documentos de una colección**
 
      paisesFacade.deleteMany("idpais",paises.getIdpais());


**Elimina múltiples  documentos de una colección**
 
      paisesFacade.deleteMany(new Document("idpais",paises.getIdpais()));


**Elimina todos los documentos de una colección**
 
      paisesFacade.deleteAll();
   
    <span style="color:blue">some *blue* text</span>.
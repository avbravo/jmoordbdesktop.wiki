**Utilidades bases datos y collecciones**

Estas son utilidades para el manejo de la base de datos y colecciones

# Obtener la lista de colecciones en la base de datos.

**public List<String> listCollecctions()**

**Ejemplo:**

    List<String> list =facturasFacade.listCollecctions();
    if(list.isEmpty()){
      System.out.println("No hay colecciones en la base de datos");
    }else{
         list.forEach((s) -> {
          System.out.println("coleccion: "+s);
         });
    }

**Salida**

    coleccion continentes
    coleccion provincias
    coleccion autoincrementable
    coleccion paises
    coleccion planetas


## Verificar si existe una colección en la base de datos

**public Boolean existsCollection(String nameCollection)**

        if(facturasFacade.existsCollection("continentes")){
            System.out.println("Existe la coleccion");
        }else{
            System.out.println("no existe la coleccion");
        }


## Crear una coleccion
**public Boolean createCollection(String nameCollection)**

    if(facturasFacade.createCollection("facturas")){
            System.out.println("se creo la coleccion");
        }else{
            System.out.println("no se pudo crear la coleccion "+facturasFacade.getException());
        }


## Eliminar una colección

**public Boolean drop()**

 Elimina la colección actual indicada en el facade.

**Ejemplo 1:**

          if(facturasFacade.drop()){
              System.out.println("se elimino facturas");
          }else{
              System.out.println("no se elimino la coleccion facturas "+facturasFacade.getException());
             
          }


**public Boolean drop(String collection)**

Elimina la coleccion que se indique en el parametro

**Ejemplo 2:**

         if(facturasFacade.drop("facturas")){
              System.out.println("se elimino facturas");
          }else{
              System.out.println("no se elimino la coleccion facturas "+facturasFacade.getException());
             
          }

## Eliminar la base de datos y las colecciones que tiene
public Boolean dropDatabase()

 
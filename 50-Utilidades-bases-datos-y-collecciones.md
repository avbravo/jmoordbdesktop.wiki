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
    ** public Boolean createCollection(String nameCollection)**

    if(facturasFacade.createCollection("facturas")){
            System.out.println("se creo la coleccion");
        }else{
            System.out.println("no se pudo crear la coleccion "+facturasFacade.getException());
        }

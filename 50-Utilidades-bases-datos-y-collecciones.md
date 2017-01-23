**Utilidades bases datos y collecciones**

Estas son utilidades para el manejo de la base de datos y colecciones

# Obtener la lista de colecciones en la base de datos.

    public List<String> listCollecctions()

**Ejemplo:**

    List<String> list =facturasFacade.listCollecctions();
    if(list.isEmpty()){
      System.out.println("No hay colecciones en la base de datos");
    }else{
         list.forEach((s) -> {
          System.out.println("coleccion: "+s);
         });
    }
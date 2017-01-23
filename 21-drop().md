**drop()**

Cuando necesitemos eliminar una colección utilizamos el método drop()

  **public Boolean drop() **
   Elimina la colección actual
 
  **public Boolean drop(String collection)**
  Elimina la colección que se pase como parametro.


## Ejemplo 1:

    if(facturasFacade.drop()){
              System.out.println("se elimino facturas");
          }else{
              System.out.println("no se elimino la coleccion facturas "+facturasFacade.getException());
             
          }



## Ejemplo 2:

        if(facturasFacade.drop("facturas")){
              System.out.println("se elimino facturas");
          }else{
              System.out.println("no se elimino la coleccion facturas "+facturasFacade.getException());
             
          }
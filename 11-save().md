# Save() 

Para guardar documentos usamos el método save()

**Sintaxis:**
Boolean save(T t, Boolean... verifyID);

**T t:** Representa al entity que sera guardado

**Boolean... verifyID:**
  Es opcional su valor por defecto es true que indica al framework que realice la verificación de la integridad y no permita la duplicidad de documentos con la misma llave primaria.  Si se pasa el valor de **false** indicara que no debe buscar la llave primaria en el proceso de guardar un documento, el parámetro indica a jmoordb, que el usuario realizo o no el proceso de verificación.


## Ejemplo 1 : 

   Verifica automáticamente que no se repita la llave primaria. Si existe un documento con esa llave no lo 
guarda. El método getException() envía el mensaje de lo ocurrido en el framework.


  >        Planetas    planetas = new Planetas("tierra", "Tierra", new Date());
           if (planetasFacade.save(planetas)) {
                System.out.println("guardado planeta");
            }else{
                System.out.println("no se guardo el planeta "+planetasFacade.getException());
            }



## Ejemplo 2: 
El usuario verifica si existe el documento previamente mediante el método find(), el parámetro verifyID =false  se le indica al framework que al invocar el método save() no realice la verificación de llave primaria, ya que esta fue realizada por el usuario.


   >
          Planetas    planetas = new Planetas("tierra", "Tierra", new Date());

           Planetas p1 = planetasFacade.find("idplaneta", "tierra");

            if(p1 != null){

                 if (planetasFacade.save(planetas)) {
                      System.out.println("guardado planeta");
                 }else{
                     System.out.println("no se guardo el planeta "+planetasFacade.getException());
                  }

            }else
            {
               //Ya existe un planeta con ese idplaneta
            }

## Documento

{
       "_id" : ObjectId("587ed838b2a08a10d012327d"),

        "idplaneta" : "marte",

        "planeta" : "Marte"

}

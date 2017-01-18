# Insertar un documento

Para insertar un documento en MongoDB mediante jmoordb, invocamos el método save del facade correspondiente.

           Planetas planetas = new Planetas();

            planetas.setIdplaneta("marte");

            planetas.setPlaneta("Marte");

            planetas.setFecha(new Date());

           Planetas p1 = planetasFacade.find("idplaneta", "tierra");

            if(p1.getIdplaneta() != null){

                planetasFacade.save(planetas);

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

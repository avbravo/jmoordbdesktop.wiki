# Find()

Los métodos para realizar búsquedas en los documentos son implementados mediante el AbstractFacade

## T Find(String key, Object value);

Busca un documento en base a la clave y valor pasados.

           Planetas p1 = planetasFacade.find("idplaneta", "tierra");
            if(p1.getIdplaneta() == null){
                System.out.println("No hay un planeta con ese codigo");
            }else
            {
                System.out.println(""+p1.toString());
            }




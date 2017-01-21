# Find()

Devuelve el documento de la colección que coincida con los parámetros de búsqueda.

## Métodos
**public T find(String key, Object value);**

**public T find(Document document)**

**public T find(String key, Integer value)**

## Ejemplo:
**T find(String key, Object value);**

Busca un documento en base a la clave y valor pasados.

           Planetas p1 = planetasFacade.find("idplaneta", "tierra");
            if(p1 == null){
                System.out.println("No hay un planeta con ese codigo");
            }else
            {
                System.out.println(""+p1.toString());
            }


## Salida
Planetas{idplaneta=tierra, planeta=Tierra, fecha=Mon Jan 16 21:24:06 EST 2017}



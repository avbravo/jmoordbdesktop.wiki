# Find()

Los métodos para realizar búsquedas en los documentos son implementados mediante el AbstractFacade

## T Find(String key, Object value);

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


## Si es un documento con @Embedded

   El método find() devolvera todas las clases definidas con los valores correspondientes.

    public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    @Embedded

    private Planetas planetas;



    @Override

    public String toString() {

        return "Continentes{" + "idcontinente=" + idcontinente + ", continente=" + continente + ", planetas=" + planetas + '}';

    }

  

Coleccion: Continentes

{
        "_id" : ObjectId("587ee8fdb2a08a17e1782629"),

        "idcontinente" : "am",

        "continente" : "America",

        "planetas" : {

                "idplaneta" : "tr",

                "planeta" : "Tierra",

                "fecha" : ISODate("2017-01-18T04:03:08.872Z")

        }

}



##En el controller

            Continentes c = continentesFacade.find("idcontinente", "am");

            if(c == null){

                System.out.println("No hay un continente con ese codigo");

            }else
            {

                System.out.println(""+c.toString());
                System.out.println("Planeta: " +c.getPlanetas().getPlaneta());

            }

**Salida:**
   
Continentes{idcontinente=am, continente=America, planetas=Planetas{idplaneta=tr, planeta=Tierra, fecha=Tue Jan 17 23:10:49 EST 2017}}

Planeta: Tierra

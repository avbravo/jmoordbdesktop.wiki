## Find() con Documentos @Embedded

   El método T find() devolverá todas las clases definidas con los valores correspondientes.
  
   Cargara los datos de los atributos de la clase Continentes y del Documento embebido Planetas.

   Si es una lista embebida también cargara todos los documentos embebidos en la lista.
   

Ejemplo:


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

# Listas Embebidas

Una lista embebida es una lista de documentos que se almacenan dentro de otro documento, se especifica mediante la anotación  @Embedded, que generara  un List<T> que sera almacenado dentro del documento principal.



@Getter

@Setter

public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    @Embedded

    private List<Planetas> planetas;

}


## Controller

    Continentes continentes = new Continentes();

    continentes.setIdcontinente("am");

    continentes.setContinente("America");

   
    Planetas planetas = new Planetas();

    planetas.setIdplaneta("tr");

    Planetas  p1 = planetasFacade.findBy(planetas);

    Planetas  p2 = planetasFacade.findById(new Document("idplaneta","mr");

    Planetas  p3 = planetasFacade.findById(new Document("idplaneta","jp");
   
   List<Planetas> list = new ArrayList<>();
 
   list.add(p1);

   list.add(p2);

   list.add(p3);

  
   continentes.setPlanetas(list);

   if (continentesFacade.save(continentes)) {
   }


## Documento Generado

{
        "_id" : ObjectId("587e764fa6cca9373a3c37a7"),

        "idcontinente" : "am",

        "continente" : "America",

        "planetas" : [

                {
                        "idplaneta" : "tr",

                        "planeta" : "Tierra"

                },

                {

                        "idplaneta" : "mr",

                        "planeta" : "Marte"

                },

                {
                        "idplaneta" : "jp",

                        "planeta" : "Jupiter"
                }

        ]

}






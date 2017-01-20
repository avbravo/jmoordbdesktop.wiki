# Listas Referencias

Una lista referenciada es una lista de documentos que solo se almacena la llave primaria y que son usadas como referencia para cargar automáticamente el contenido del documento referenciado.



@Getter

@Setter

public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    @Referenced(documment = "Planetas",field = "idplaneta",javatype="String",lazy=true, facade="com.avbravo.ejb.Planetas")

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
        "_id" : ObjectId("587e7747a6cca937ac6fb6bf"),

        "idcontinente" : "am",

        "continente" : "America",

        "planetas" : [

                {

                        "idplaneta" : "tr"

                },

                {
                        "idplaneta" : "mr"

                },

                {

                        "idplaneta" : "jp"

                }

        ]

}

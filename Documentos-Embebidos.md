# Documentos Embebidos

Un documento embebido es el que se almacena dentro de otro documento, se especifica mediante la anotación  @Embedded, que generara el Document que sera almacenado dentro del documento principal.



@Getter

@Setter

public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    ** **@Embedded** **

    private Planetas planetas;

}


## Controller

   Continentes continentes = new Continentes();

   continentes.setIdcontinente("am");

   continentes.setContinente("America");

   
//Se implementa buscando el Planeta en otro documento o creando uno nuevo

    Planetas planetas = new Planetas();

    planetas.setIdplaneta("tr");

    Planetas  p1 = planetasFacade.findBy(planetas);


   continentes.setPlanetas(p1);

if (continentesFacade.save(continentes)) {
}


## Documento Generado

{

        "_id" : ObjectId("587e7119a6cca934f26c69e9"),

        "idcontinente" : "am",

        "continente" : "America",

        "planetas" : {

                "idplaneta" : "tr",

                "planeta" : "Tierra"

        }

}





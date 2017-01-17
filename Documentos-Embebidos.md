# Documentos Embebidos

Un documento embebido es el que se almacena dentro de otro documento.

Usar la anotacion @Embedded

@Getter

@Setter

public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    @Embedded

    private Planetas planetas;

}


## Controller
   Continentes continentes = new Continentes();
   continentes.setIdcontinente("am");
   continentes.setContinente("America");
   
//Se implementa buscando el Planeta en otro documento o creando uno nuevo
    Planetas planetas = new Planetas();
    planetas.setIdplaneta("mr");
    Planetas  p1 = planetasFacade.findBy(planetas);

//O Creando un objeto directamente
Planetas p1 = new Planetas("mr", "Marte",   new Date());


   continentes.setPlanetas(p1);

if (continentesFacade.save(continentes)) {
}


## Documento Generado




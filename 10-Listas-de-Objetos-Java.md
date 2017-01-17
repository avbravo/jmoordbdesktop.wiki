# Listas de Objetos Java

 Para List<> de tipos de datos Java
 
(String, Integer, Double )

No se especifica ninguna anotación, solo se define.


## Entity
@Getter

@Setter

public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    @Referenced(documment = "Planetas",field = "idplaneta")

    private List<Planetas> planetas;
    
       private List<String> gente;

}


## Controller

 continentes.setIdcontinente("am");

            continentes.setContinente("America");

 List<String> l1 = new ArrayList<>();

            l1.add("Uno");

            l1.add("Dos");

            l1.add("Tres");

  continentes.setGente(l1);


continentesFacade.save(continentes);
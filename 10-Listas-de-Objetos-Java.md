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

    private List<String> ciudades;

}


## Controller

    Continentes continentes = new Continentes();

    continentes.setIdcontinente("am");

    continentes.setContinente("America");


     List<String> list = new ArrayList<>();

            list.add("Panama");

            list.add("Los Santos");


     continentes.setGente(list);


     continentesFacade.save(continentes);

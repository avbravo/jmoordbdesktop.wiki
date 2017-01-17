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


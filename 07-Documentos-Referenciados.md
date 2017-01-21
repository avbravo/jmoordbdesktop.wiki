# Documentos Referenciados

Un documento referenciado en jmoordb es un documento que guarda solo la referencia al campo llave del otro documento, de manera que no se almacene el contenido del documento referenciado dentro de el. El framework, realiza las operaciones para serializar y deserializarlo respectivamente. 

**Anotación:**

**@Referenced(documento="", field="",javatype="",lazy="",facade="com.mypaquete.EntityFacade")**

* document: Es el nombre del documento relacionado

* field: Nombre del campo llave que identifica al documento en una coleccion

* javatype: Indica el tipo de datos de la llave primaria.

    **String**: Tipo predeterminado de la llave primaria.

    **Integer**: Para tipo de datos Integer de la llave primaria

* lazy: Indica si se debe recorrer o no los documentos en las colecciones referenciados.
   
  **false**: Indica que al buscar en una Colección buscara en la colección relacionada.
>
   Continentes{idcontinente=oc, continente=Oceania, 
              planetas=[**Planetas**{idplaneta=tierra, planeta=Tierra, fecha=null},
                       **Planetas**{idplaneta=marte, planeta=Marte, fecha=null}]}

   **true**: Solo devolverá el valor del campo relacionado los demás atributos seran null.   
 
   >
Continentes{idcontinente=oc, continente=Oceania, planetas=[**Planetas**{idplaneta=tierra, planeta=null, fecha=null}, **Planetas**{idplaneta=marte, planeta=null, fecha=null}]}


* facade: Indicar el paquete y nombre del Facade referenciado.



@Getter

@Setter

public class Continentes {

    @Id

    private String idcontinente;

    private String continente;

    @Referenced(documment = "Planetas", field = "idplaneta",javatype="String", lazy = true,facade="com.avbravo.ejb.Planetas")

    private Planetas planetas;

}


## Controller

    Continentes continentes = new Continentes();

    continentes.setIdcontinente("am");

    continentes.setContinente("America");

   
    Planetas planetas = new Planetas();

    planetas.setIdplaneta("tr");

    Planetas  p1 = planetasFacade.findBy(planetas);


   continentes.setPlanetas(p1);

if (continentesFacade.save(continentes)) {
}


## Documento Generado

Nota: Solo se almacena el valor del atributo relacionado, en el ejemplo idplaneta.

{
        "_id" : ObjectId("587e73eba6cca93639449808"),

        "idcontinente" : "am",

        "continente" : "America",

        "planetas" : {

               "idplaneta" : "tr"

        }

}

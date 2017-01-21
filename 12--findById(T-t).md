# 12- findById(T t)

**Busca un documento por la llave primaria.**

Se pasa un objeto de tipo entidad con el campo llave con el valor a buscar y al invocar el método findById() el framework identifica el campo llave y realiza la búsqueda devolviendo un objeto del mismo tipo que el Entity.

## Ejemplo:

>
  
  Planetas planetas =new Planetas();

  planetas.setPlaneta("tierra");

  Planetas p1 = planetasFacade.findById(planetas);

   if(p1 == null){

      System.out.println("---no hay planetas");

   }else

   {

    System.out.println("el planeta es "+p1.toString());

  }

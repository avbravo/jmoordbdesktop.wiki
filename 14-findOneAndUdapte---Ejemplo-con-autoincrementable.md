# findOneAndUpdate

Muchas veces necesitamos incrementar el valor de un campo y retornarlo, por ejemplo para autoincrementable

**Documentación de referencia**

[https://docs.mongodb.com/v3.2/reference/method/db.collection.findOneAndUpdate/](https://docs.mongodb.com/v3.2/reference/method/db.collection.findOneAndUpdate/)


## Implementaremos el método  

 **public T findOneAndUpdate(String key, String value,String field,Integer... incremento)**


 **public T findOneAndUpdate(Document doc, String field, Integer... incremento)**

 **public T findOneAndUpdate(Document doc, Document inc, Integer... incremento)**

 
**Key** : es el campo a buscar

**value**: el valor de ese campo

**field**: es el campo numérico a implementar

**incremento**: Opcional si no se pasa ningún valor incrementa en uno el campo






***


**Problema 1:**

![https://4.bp.blogspot.com/-fGm228yI6W0/WG5hEbKmzeI/AAAAAAAAID8/YKN29b4s6aoJoxIbOlOuKXt_hBRmJ3nmQCLcB/s320/agenda.png](https://4.bp.blogspot.com/-fGm228yI6W0/WG5hEbKmzeI/AAAAAAAAID8/YKN29b4s6aoJoxIbOlOuKXt_hBRmJ3nmQCLcB/s320/agenda.png)


Existe una colección de documentos donde se maneja un campo entero que funcionara como autoincrementable:  

**Agenda**
      {"Id":1,"evento":"A"},

      {"Id":2,"evento":"B"},

      {"Id":3,"evento":"C"}

Si se elimina el evento 3, 

**Agenda**
       {"Id":1,"evento":"A"},
  
       {"Id":2,"evento":"B"}

Cuando se desee insertar un documento  con el {"evento":"D"}, se pueden producir algunas situaciones

**1. Utilizar la función count() **para conocer la cantidad de documentos que tiene la colección, este devolverá 2 y al sumarle 1 tendrá el valor de 3, que ya fue usado para el {"evento":"C"}. 
Al insertarlo quedaría de la siguiente manera:


**Agenda**

       {"Id":1,"evento":"A"},

       {"Id":2,"evento":"B"},

        {"Id":3,"evento":"D"}

**2. Si buscamos el ultimo documento de la colección** 
      {"Id":2,"evento":"B"} , el valor del id es 2 al sumarle 1 quedara en 3, por lo tanto al insertar el evento {"evento":"D"} a la colección este tendría el valor de 3 para el id y este ya fue usado en el       
      {"evento" :"C"}.

Al insertarlo quedaría de la siguiente manera:

**Agenda**
        {"Id":1,"evento":"A"},

        {"Id":2,"evento":"B"},
        
        {"Id":3,"evento":"D"}


## Utilizando findOneAndUpdate()

## Ejemplo 1: Autoincrementable almacenado en un documento de control

Contamos con una coleccion para almacenar facturas, y el atributo idfactura debe incrementarse automaticamente.

      @Getter
      @Setter
      public class Facturas {

      @Id
      private Integer idfactura;
      private Double ventas;

      public Facturas() {
      }

      public Facturas(Integer idfactura, Double ventas) {
          this.idfactura = idfactura;
         this.ventas = ventas;
      }

     @Override
      public String toString() {
          return "Facturas{" + "idfactura=" + idfactura + ", ventas=" + ventas + '}';
      }

     }


1- Crear una colección para que lleve el contador de los documentos y sus id que se usan en otras colecciones. 

**Definir el entity: Autoincrementable**

    @Getter
    @Setter
    public class Autoincrementable {
      @Id
      private String documento;
      private Integer contador;
      public Autoincrementable() {
      }

     public Autoincrementable(String documento, Integer contador) {
        this.documento = documento;
        this.contador = contador;
     }
      @Override
      public String toString() {
          return "Autoincrementable{" + "documento=" + documento + ", contador=" + contador + '}';
      }
    }

**Crear el facade**

public class AutoincrementableFacade extends AbstractFacade < Autoincrementable > {

    public AutoincrementableFacade( ){
        super(Autoincrementable.class, "fantasy", "autoincrementable");
    }

    @Override
    protected MongoClient getMongoClient() {
         MongoClient mongoClient = new MongoClient();
         return mongoClient;
    }
 @Override
    public Object findById(String key, String value) {
       return find(key,value);
    }

    @Override
    public Object findById(String key, Integer value) {
        return find(key,value);
    }
}


**En el Controller**

   Debemos inicializar el documento Autoincrementable, donde le indicamos el nombre del documento y el contador iniciar para llevar el control. Todos los documentos que se desee controlar su autoincrementable deben ser almacenados aquí.
En el ejemplo lo inicializamos en 0.

       public void iniciarAutoicrementable(){
        try {
            Autoincrementable autoincrementable = new Autoincrementable("facturas", 0);
            if(autoincrementableFacade.save(autoincrementable)){
                  System.out.println("guardado "); 
            }else{
                System.out.println("no se guardo "+autoincrementableFacade.getException());
            }
            
            
        } catch (Exception e) {
            System.out.println("iniciarAutoincrementable() "+e.getLocalizedMessage());
           
        }
    }

**Si consultamos el documento**

 db.autoincrementable.find().pretty()                                            
{
        "_id" : ObjectId("58861fdba6cca9146fbb2039"),
        "documento" : "facturas",
        "contador" : 0
}


Guardar una factura



De esta manera en la colección Agenda utilizara el valor que devuelva el campo valor de la colección 

**Autoincrementable.**

El método findOneAndUpdate() busca el documento que cumpla la condición y realiza el incremento automático y devuelve el documento actualizado.

// incrementa en 1 el campo Valor

findOneAndUpdate("Documento", "Agenda", "Valor"); 

// incrementa en 8 el campo Valor, le podemos indicar el valor que deseamos de incremento

findOneAndUpdate("Documento", "Agenda", "Valor",8); 

**Al insertarlo quedaría de la siguiente manera:**

Incrementa el campo valor y devuelve el documento actualizado
 **Autoincrementable{"Documento":"Agenda","Valor":4}**

y este se asigna al id de la colección Agenda
   Agenda
          
         {"Id":1,"evento":"A"}
         
         {"Id":2,"evento":"B"}

         {"Id":4,"evento":"D"}**


**Código en Java:**

    Autoincrementable autoincrementable = new Autoincrementable();
 
    autoincrementable=autoincrementableFacade.findOneAndUpdate("Documento", "Agenda", "Valor");

    agenda.setIdagenda(autoincrementable.getValor());


![](https://1.bp.blogspot.com/-jOnDAaDLCMA/WG5uYnHBeLI/AAAAAAAAIEY/7yR6v8NgxigFzlhkQZX1M38BOzD1qiIjwCLcB/s320/b.png)
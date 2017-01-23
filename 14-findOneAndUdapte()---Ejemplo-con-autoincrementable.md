# findOneAndUpdate

Muchas veces necesitamos incrementar el valor de un campo y retornarlo, por ejemplo para autoincrementable

**Documentación de referencia**

[https://docs.mongodb.com/v3.2/reference/method/db.collection.findOneAndUpdate/](https://docs.mongodb.com/v3.2/reference/method/db.collection.findOneAndUpdate/)


## Implementaremos el método  

    public T findOneAndUpdate(String key, String value,String field,Integer... incremento)


    public T findOneAndUpdate(Document doc, String field, Integer... incremento)

    public T findOneAndUpdate(Document doc, Document inc, Integer... incremento)

 
**Key** : es el campo a buscar

**value**: el valor de ese campo

**field**: es el campo numérico a implementar

**incremento**: Opcional si no se pasa ningún valor incrementa en uno el campo






***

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
        super(Autoincrementable.class, "mydatabase", "autoincrementable");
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


**Guardar una factura**

      public void guardarFactura() {
        try {
            //Busca el contador de facturas, lo incrementa en uno  y devuelve el objeto.
            Autoincrementable autoincrementable = new Autoincrementable();
            autoincrementable = autoincrementableFacade.findOneAndUpdate("documento", "facturas", "contador");
            Integer id = autoincrementable.getContador();
            
           //Guarda la factura
            Facturas facturas = new Facturas();
            facturas.setIdfactura(id);
            facturas.setVentas(5085.23);
            if (facturasFacade.save(facturas)) {
                System.out.println("guardado");
            } else {
                System.out.println("No se guardo " + facturasFacade.getException());
            }

        } catch (Exception e) {
            System.out.println("guardarFactura() " + e.getLocalizedMessage());
        }
    }


Si consultamos la colección autoincrementable, podemos comprobar que se consulto el documento facturas y automáticamente se incremento en uno el valor del contador.

    db.autoincrementable.find().pretty()                                                            
    {
        "_id" : ObjectId("58861fdba6cca9146fbb2039"),
        "documento" : "facturas",
        "contador" : 1   
    }





Si consultamos la colección facturas


    db.facturas.find().pretty()                                                     
    {
        "_id" : ObjectId("58863489a6cca91a36d27b3a"),
        "idfactura" : 1,
        "ventas" : 5085.23
    }






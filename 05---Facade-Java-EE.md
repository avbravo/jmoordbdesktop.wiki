# Facade Java EE


Para la versión Enterprise Edition de Java definimos los Facade de manera sencilla

## Pasos:

*  Injectar MongoClientProvider
 
* En el constructor invocar el método super(Entity.class,"basedatos,"clase")
   super(Pais.class, "mydatabase", "paises");

* Implementar el método getMongoClient()


## Ejemplo



import com.mongodb.MongoClient;

import java.util.ArrayList;

import java.util.List;

import java.util.logging.Level;

import java.util.logging.Logger;

import javax.ejb.EJB;

import javax.ejb.Stateless;

import org.bson.Document;

/** *

@author avbravo */

 @Stateless

public class PaisesFacade extends AbstractFacade {

    @EJB

    MongoClientProvider mongoClientProvider;


  @Override

  protected MongoClient getMongoClient() {

      return mongoClientProvider.getMongoClient();

  }



  public PaisesFacade() {      

    super(Planetas.class, "mydatabasae", "planetas");

 }

 @Override

    public Object findById(String value, String key ){

        return find(key, value);
    }

 @Override

     public Object findById(String value, Integer key) {


        return find(key, value);


    }

}
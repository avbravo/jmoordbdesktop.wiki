# MongoClientProvider

Permite administrar la conexión a MongoDB mediante jmoordb sin necesidad de especificar JNDI.







import javax.annotation.PostConstruct;

import javax.ejb.ConcurrencyManagement;

import javax.ejb.ConcurrencyManagementType;

import javax.ejb.Lock;

import javax.ejb.LockType;

import javax.ejb.Singleton;

import com.mongodb.MongoClient;

@Singleton

@ConcurrencyManagement(ConcurrencyManagementType.CONTAINER)

public class MongoClientProvider {

    private MongoClient mongoClient = null;
		
	@Lock(LockType.READ)
	public MongoClient getMongoClient(){	
		return mongoClient;
	}
	
	@PostConstruct
	public void init() {
            try {
              String database="";
              String username="";
              String password="";
              String host="localhost";
              String port="27017";
              char[] charArray = password.toCharArray();
              MongoCredential credential = MongoCredential.createCredential(username, database, charArray);
             MongoClient mongoClient = new MongoClient(new ServerAddress(host,port), Arrays.asList(credential));
              //  mongoClient = new MongoClient();
            } catch (Exception e) {
                JSFUtil.addErrorMessage("init() "+e.getLocalizedMessage());
            }
				
	}		
}




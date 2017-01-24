#  MongoClientProvider para Java Standar Edition

Gestiona la conexión con MongoDB, donde especificamos el host, puerto, usuario y password.

>
    import com.mongodb.MongoClient;

    /**
    *
    * @author avbravo
    */

    public class MongoClientProvider {

    private MongoClient mongoClient = null;

    public MongoClient getMongoClient() {

        mongoClient = new MongoClient();

        try {

            /**

             * autentificacion si deseamos establecer la conexión le quitamos los comentarios

             */

              /*
             String database = "";
            String username = "";
            String password = "";
            String host = "localhost";
            int port = 27017;
            char[] charArray = password.toCharArray();
            MongoCredential credential = MongoCredential.createCredential(username, database, charArray);
            mongoClient = new MongoClient(new ServerAddress(host, port), Arrays.asList(credential));
             */

            
        } catch (Exception e) {

           System.out.println("getMongoClient() "+e.getLocalizedMessage());

        }
        return mongoClient;

      }

   
}
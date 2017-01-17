# Modelo

## Java Estandar Edition

       DataBase                                  Data                         Controller        View
{ MongoDB/OrientDB } ---- [ jmoordb ] ---[  {Entity} --{  Facade } ] --<>[ {Controller } --- { Vista }]  


## Java Enterprise  Edition

       DataBase                                  Data                         Controller        View
{ MongoDB/OrientDB }---- [ jmoordb ] --- Data:[  {Servidor Java EE} --{  EJB } ] -[  {Entity} -- {  Facade } ] --<>[ {Controller } --- { Vista }]  
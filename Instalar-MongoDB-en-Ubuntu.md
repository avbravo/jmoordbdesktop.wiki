# Instalar MongoDB en Ubuntu


1. Descargarlo desde

https://www.mongodb.org/downloads

2. Descomprimir el archivo y renombrar la carpeta como mongodb

 tar xzvf mongodb-linux-x86_64-ubuntu1404-3.2.6.tgz

2.1 renombrar

mv  mongodb-linux-x86_64-ubuntu1604-3.2.8 mongodb


2.2 copiarlo la ruta /home/avbravo/mongodb

3. Agregarlo al path en /etc/profile

   sudo gedit /etc/profile

   export PATH=$PATH:/home/avbravo/mongodb 

   Guardamos el archivo.

4. Desde la consola ejecutamos

   export PATH=$PATH:/home/avbravo/mongodb


5. Crear el directorio data

   sudo mkdir -p /data/db

6. Darle permisos de escritura a la carpeta

   sudo chmod 777 /data/db

7. Ejecutarlo

   cd mongodb/bin

Tenemos dos formas una básica mediante mongod para consola 

  ./mongod

y otra con interfaz web 

./mongod --rest
 	
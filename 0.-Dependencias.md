#Dependencias

Cree un proyecto Maven o Gradle y agregue la dependencia.

## Maven 

Edite el archivo pom.xml y agregue

<repositories>

    <repository>

      <id>jitpack.io</id>

       <url>https://jitpack.io</url>

    </repository>

</repositories>


<dependencies>  

     <dependency>

       <groupId>com.github.avbravo</groupId>
    
        <artifactId>jmoordb</artifactId>
 
       <version>0.1</version>

    </dependency>

</dependencies>


## Gradle
Agregue a build.gradle
allprojects {

		repositories {

			...

			maven { url "https://jitpack.io" }

		}

	}


Agregue la dependencia

dependencies {

	        compile 'com.github.avbravo:jmoordb:0.1'

	}


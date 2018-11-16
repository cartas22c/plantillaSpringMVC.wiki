# Welcome to the plantillaSpringMVC wiki!

## Creacion del proyecto


### 1. Insertar en el pom las siguientes lineas para forzar el uso del compilardor 1.8:
	<properties>
		<maven.compiler.source>1.8</maven.compiler.source>
		<maven.compiler.target>1.8</maven.compiler.target>
	</properties>

2. Insertar en el pom las dependencias de Spring:
               <dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>5.1.2.RELEASE</version>
		</dependency>

                <dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>5.1.2.RELEASE</version>
		</dependency>

                  <dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-web</artifactId>
			<version>5.1.1.RELEASE</version>
		</dependency>

		<!-- https://mvnrepository.com/artifact/org.springframework/spring-webmvc -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>5.1.1.RELEASE</version>
		</dependency>


### 3. Cambio de la version de Java en el Build Path

### 4. Inserccion de los JARs: 
jstl , servlet-api, standar

### 5. Actulizar proyecto Maven --> Update Maven Project
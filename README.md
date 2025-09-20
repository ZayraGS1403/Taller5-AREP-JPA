# Taller 5 AREP - Tutorial JPA con Spring Boot

## Descripción

Este proyecto es un tutorial básico de **Java Persistence API (JPA)** desarrollado con **Spring Boot** como parte del Taller 5 de la clase AREP. El proyecto demuestra cómo implementar operaciones CRUD básicas utilizando JPA con una base de datos H2 en memoria.

## ¿Qué hace la aplicación?

La aplicación implementa un sistema de gestión de clientes (`Customer`) que demuestra las siguientes funcionalidades de JPA:

1. **Persistencia de entidades**: Creación y almacenamiento de objetos `Customer` en base de datos
2. **Consultas básicas**: 
   - Búsqueda de todos los clientes
   - Búsqueda por ID
   - Búsqueda por apellido (último nombre)
3. **Repositorio JPA**: Uso de `CrudRepository` para operaciones CRUD automáticas
4. **Base de datos H2**: Base de datos en memoria para desarrollo y testing

## Componentes principales

- **Customer**: Entidad JPA que representa un cliente con ID, nombre y apellido
- **CustomerRepository**: Repositorio que extiende `CrudRepository` con métodos personalizados
- **AccessingDataJpaApplication**: Aplicación principal con `CommandLineRunner` que ejecuta demostraciones

## Tecnologías utilizadas

- Java 21
- Spring Boot 3.5.5
- Spring Data JPA
- Base de datos H2 (en memoria)
- Maven

## Requisitos previos

- Java 21 o superior
- Maven 3.6 o superior
- Git

## Descarga e instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/ZayraGS1403/Taller5-AREP-JPA.git
cd tallet5
```

### 2. Compilar el proyecto

```bash
mvn clean compile
```

### 3. Ejecutar tests (opcional)

```bash
mvn test
```

## Cómo ejecutar la aplicación

### Opción 1: Usando Maven

```bash
mvn spring-boot:run
```

### Opción 2: Compilar y ejecutar JAR

```bash
mvn clean package
java -jar target/Tallet5-0.0.1-SNAPSHOT.jar
```

### Opción 3: Desde IDE

- Abrir el proyecto en tu IDE favorito (IntelliJ IDEA, Eclipse, VS Code)
- Ejecutar la clase `AccessingDataJpaApplication.java`

## Salida esperada

Al ejecutar la aplicación, verás en la consola:

```
Customers found with findAll():
-------------------------------
Customer[id=1, firstName='Jack', lastName='Bauer']
Customer[id=2, firstName='Chloe', lastName='O'Brian']
Customer[id=3, firstName='Kim', lastName='Bauer']
Customer[id=4, firstName='David', lastName='Palmer']
Customer[id=5, firstName='Michelle', lastName='Dessler']

Customer found with findById(1L):
--------------------------------
Customer[id=1, firstName='Jack', lastName='Bauer']

Customer found with findByLastName('Bauer'):
--------------------------------------------
Customer[id=1, firstName='Jack', lastName='Bauer']
Customer[id=3, firstName='Kim', lastName='Bauer']
```

## Estructura del proyecto

```
src/
├── main/
│   └── java/
│       └── co/
│           └── edu/
│               └── escuelaing/
│                   └── tallet5/
│                       ├── AccessingDataJpaApplication.java  # Aplicación principal
│                       ├── Tallet5.java                      # Clase básica (Hello World)
│                       ├── entity/
│                       │   └── Customer.java                 # Entidad JPA Customer
│                       └── repository/
│                           └── CustomerRepository.java       # Repositorio JPA
└── test/
    └── java/
```

## Características técnicas

- **Base de datos**: H2 en memoria (se reinicia en cada ejecución)
- **Configuración**: Configuración automática de Spring Boot
- **ORM**: Hibernate como implementación JPA por defecto
- **Logging**: SLF4J para mostrar resultados en consola

## AWS CLI - Ejemplo de uso

En el archivo `salidas-cli.txt` se encuentra un ejemplo práctico de cómo crear una instancia EC2 usando comandos de AWS CLI, incluyendo:

- Creación de grupos de seguridad
- Configuración de reglas de acceso (puertos 22 y 3389)
- Salidas JSON de los comandos ejecutados

Este ejemplo complementa el aprendizaje mostrando cómo desplegar infraestructura en la nube donde podría ejecutarse esta aplicación.
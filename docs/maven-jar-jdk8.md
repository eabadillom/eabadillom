# Guía: Crear proyecto Java con Maven (JAR ejecutable en JDK 8) y depuración en VS Code

---

## 1. Creación del proyecto con Maven

Ejecuta el siguiente comando en la terminal para generar la estructura base del proyecto usando el arquetipo estándar:

```bash
mvn archetype:generate \
  -DgroupId=com.tuempresa.proyecto \
  -DartifactId=mi-biblioteca-ejecutable \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5 \
  -DinteractiveMode=false
```

* **`-DgroupId`**: Paquete base de tu organización o proyecto.
* **`-DartifactId`**: Nombre del proyecto y del archivo `.jar` resultante.
* **`-DarchetypeArtifactId`**: Plantilla base con una clase `App.java` que contiene el método `main`.
* **`-DinteractiveMode=false`**: Crea el proyecto directamente sin pedir confirmaciones paso a paso.

---

## 2. Configuración del `pom.xml` (JDK 8 + JAR Ejecutable sin dependencias externas)

Edita el archivo `pom.xml` en la raíz del proyecto para fijar la versión de compilación a **Java 8** y definir la clase principal en el manifiesto del `.jar`.

> **Nota:** Si el `pom.xml` generado incluye `<maven.compiler.release>`, elimínalo para evitar conflictos con JDK modernos instalados en el sistema.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.tuempresa.proyecto</groupId>
  <artifactId>mi-biblioteca-ejecutable</artifactId>
  <version>1.0-SNAPSHOT</version>

  <!-- 1. Propiedades para compilar en Java JDK 8 -->
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
  </properties>

  <!-- 2. Plugin para generar un JAR ejecutable simple -->
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-jar-plugin</artifactId>
        <version>3.4.2</version>
        <configuration>
          <archive>
            <manifest>
              <mainClass>com.tuempresa.proyecto.App</mainClass>
            </manifest>
          </archive>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

### Compilar y empaquetar

Ejecuta desde la raíz del proyecto:

```bash
mvn clean package
```

El archivo ejecutable se generará en `target/mi-biblioteca-ejecutable-1.0-SNAPSHOT.jar` y podrás probarlo con:

```bash
java -jar target/mi-biblioteca-ejecutable-1.0-SNAPSHOT.jar parametro1
```

---

## 3. Incluir dependencias externas (Fat JAR con `maven-shade-plugin`)

Si tu proyecto utiliza librerías de terceros (por ejemplo, Gson, Jackson, drivers JDBC, etc.) definidas en la sección `<dependencies>`, el `maven-jar-plugin` básico no las incluirá dentro del `.jar`, lo que provocará errores `ClassNotFoundException` al ejecutarlo.

Para empaquetar tu código junto con todas sus dependencias en un único archivo ejecutable (*Fat JAR* o *Uber JAR*), utiliza **`maven-shade-plugin`** en la sección `<build><plugins>` de tu `pom.xml`:

```xml
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.6.0</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
            <configuration>
              <transformers>
                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                  <mainClass>com.tuempresa.proyecto.App</mainClass>
                </transformer>
              </transformers>
              <!-- Evita conflictos de firmas digitales en dependencias externas -->
              <filters>
                <filter>
                  <artifact>*:*</artifact>
                  <excludes>
                    <exclude>META-INF/*.SF</exclude>
                    <exclude>META-INF/*.DSA</exclude>
                    <exclude>META-INF/*.RSA</exclude>
                  </excludes>
                </filter>
              </filters>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
```

Al ejecutar `mvn clean package`, Maven generará dos archivos en la carpeta `target/`:
* **`original-mi-biblioteca-ejecutable-1.0-SNAPSHOT.jar`**: Contiene únicamente tu código compilado.
* **`mi-biblioteca-ejecutable-1.0-SNAPSHOT.jar`**: El *Fat JAR* ejecutable con todas las dependencias incluidas, listo para correr con `java -jar`.

---

## 4. Configuración en Visual Studio Code

Asegúrate de tener instalada la extensión **Extension Pack for Java** de Microsoft.

### A. Configurar ejecución con JDK 8 (`.vscode/settings.json`)

Abre la paleta de comandos (`Ctrl + Shift + P` / `Cmd + Shift + P`), busca **`Preferences: Open Workspace Settings (JSON)`** y añade la ruta de tu instalación de JDK 8:

```json
{
  "java.configuration.runtimes": [
    {
      "name": "JavaSE-1.8",
      "path": "C:\\Program Files\\Java\\jdk1.8.0_xxx",
      "default": true
    }
  ]
}
```

*(En Linux/macOS usa la ruta correspondiente, por ejemplo `/usr/lib/jvm/java-8-openjdk-amd64` o `/Library/Java/JavaVirtualMachines/jdk1.8.0_xxx.jdk/Contents/Home`).*

### B. Configurar depuración con parámetros (`.vscode/launch.json`)

1. Ve a la pestaña **Ejecutar y depurar** (`Ctrl + Shift + D` / `Cmd + Shift + D`).
2. Haz clic en **crear un archivo launch.json** y selecciona **Java**.
3. Añade la propiedad `"args"` con el parámetro que recibirá tu método `main`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Depurar App con parámetro",
      "request": "launch",
      "mainClass": "com.tuempresa.proyecto.App",
      "projectName": "mi-biblioteca-ejecutable",
      "args": "miParametro"
    }
  ]
}
```

* **Múltiples argumentos:** `"args": ["param1", "param2"]`
* **Iniciar depuración:** Coloca tus *breakpoints* y presiona **`F5`**.

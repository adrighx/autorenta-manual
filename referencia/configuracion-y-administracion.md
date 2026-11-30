---
description: Para quien compila y distribuye AutoRenta - cómo se genera el JAR, el ejecutable y cómo cambiar la configuración.
---

# Configuración y administración

Esta página es para la persona que **compila y distribuye** AutoRenta, no para el usuario final.

## Generar el JAR ejecutable

El proyecto es un proyecto **Maven** con JavaFX 21. El `pom.xml` usa el plugin `maven-shade-plugin` para crear un **Fat-JAR**: un único `.jar` con el código, las librerías de JavaFX, el FXML, el CSS y el icono.

{% tabs %}
{% tab title="Desde IntelliJ" %}
1. Abre el panel **Maven** (barra derecha).
2. **AutoRentaFX → Lifecycle → clean** (doble clic).
3. **AutoRentaFX → Lifecycle → package** (doble clic).
4. El archivo se genera en `target/AutoRentaFX.jar`.
{% endtab %}

{% tab title="Desde la consola" %}
```bash
mvn clean package
```

El archivo se genera en `target/AutoRentaFX.jar`.
{% endtab %}
{% endtabs %}

La parte importante del `pom.xml`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
                <finalName>AutoRentaFX</finalName>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.example.autorentafx.Launcher</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

{% hint style="warning" %}
**La clase principal tiene que ser `Launcher`, no `HelloApplication`.** Si el `main` está en la clase que hereda de `Application`, al ejecutar el `.jar` sale el error *«JavaFX runtime components are missing»*. `Launcher` es una clase normal que llama a `Application.launch()` y evita ese problema.
{% endhint %}

## Generar el ejecutable .exe con Launch4j

[Launch4j](https://launch4j.sourceforge.net/) envuelve el `.jar` en un `.exe` de Windows con icono propio.

| Pestaña | Campo | Valor | Para qué |
| --- | --- | --- | --- |
| Basic | Output file | `AutoRentaFX.exe` | Nombre del ejecutable |
| Basic | Jar | `AutoRentaFX.jar` | El Fat-JAR que se mete dentro |
| Basic | Icon | `autorenta.ico` | Icono del `.exe` |
| Basic | Download URL | `https://adoptium.net/temurin/releases/?version=21` | Página que se abre si falta Java |
| Header | Header type | **GUI** | Sin ventana de consola detrás |
| Single instance | Mutex name | `AutoRentaFX` | Evita abrir la aplicación dos veces |
| JRE | JRE paths | `%JAVA_HOME%;%PATH%` | Dónde busca Java |
| JRE | Min JRE version | **21** | La aplicación está compilada para Java 21 |
| JRE | 64-bit required | Sí | Java 21 solo existe en 64 bits |
| JRE | Max heap size | 256 MB | Memoria máxima |
| Version info | Product / File description / Copyright | AutoRenta, Alquiler de coches por días, Adrian Ghitan 2026 | Aparece en Propiedades → Detalles del `.exe` |
| Messages | JRE not found / JRE version | Mensajes en español | Avisos al usuario si falta Java o es antiguo |

Para generarlo:

1. Abre Launch4j y pulsa el icono de **abrir** para cargar `autorenta-launch4j.xml`, o rellena los campos de la tabla.
2. Pulsa el botón del **engranaje** (*Build wrapper*).
3. En el registro de abajo debe aparecer `Successfully created ... AutoRentaFX.exe`.

También se puede generar sin interfaz:

```bash
launch4jc.exe autorenta-launch4j.xml
```

{% hint style="info" %}
En el `.xml` las rutas son relativas a la carpeta del propio `.xml`. Si el `.jar`, el `.ico` y el `.xml` están en la misma carpeta, el `.exe` se genera ahí mismo.
{% endhint %}

## Cambiar la configuración de la aplicación

| Qué cambiar | Dónde | Después |
| --- | --- | --- |
| Lista de oficinas | `PrincipalController.java` → constante `OFICINAS` | Generar el JAR y el EXE de nuevo |
| Horario (08:00 a 20:00) | `PrincipalController.java` → bucle `for` de `initialize()` | Generar el JAR y el EXE de nuevo |
| Fechas por defecto (+4 y +7 días) | `PrincipalController.java` → `initialize()` | Generar el JAR y el EXE de nuevo |
| Textos de ayuda (tooltips y F1) | `PrincipalController.java` → `prepararAyuda()` | Generar el JAR y el EXE de nuevo |
| Colores y tamaños | `estilos.css` | Generar el JAR y el EXE de nuevo |
| Versión mínima de Java, icono, mensajes | `autorenta-launch4j.xml` (o Launch4j) | Solo generar el EXE de nuevo |

## Distribución

| Canal | Archivo | Notas |
| --- | --- | --- |
| Descarga directa (web, aula virtual, nube) | `AutoRentaFX.exe` | Lo más cómodo para usuarios de Windows |
| Usuarios con bloqueo de `.exe` | `AutoRentaFX.jar` | Necesita Java 21 instalado; se abre con `java -jar` |
| GitHub Releases | `.exe` + `.jar` | Permite publicar versiones y notas de cambios |

### Instalación sin intervención (varios equipos)

Como la aplicación es portable, se puede repartir en varios equipos con un script que copie el archivo y cree el acceso directo, sin preguntar nada al usuario:

```bat
@echo off
mkdir "C:\Programas\AutoRenta"
copy /Y "\\servidor\apps\AutoRentaFX.exe" "C:\Programas\AutoRenta\"
powershell -NoProfile -Command "$s=(New-Object -ComObject WScript.Shell).CreateShortcut('%PUBLIC%\Desktop\AutoRenta.lnk');$s.TargetPath='C:\Programas\AutoRenta\AutoRentaFX.exe';$s.Save()"
```

Para desinstalarla basta con borrar la carpeta y el acceso directo.

### Firma digital

El `.exe` de esta versión **no está firmado**. Por eso Windows SmartScreen muestra un aviso la primera vez y el Control inteligente de aplicaciones lo bloquea. Para distribuirlo sin avisos habría que firmarlo con un **certificado de firma de código** de una autoridad reconocida, usando `signtool` (de Windows) o `sign4j` (incluido con Launch4j).

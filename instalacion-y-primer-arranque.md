---
description: Cómo instalar Java, descargar AutoRenta y abrirla por primera vez.
---

# Instalación y primer arranque

AutoRenta es una aplicación **portable**: no tiene instalador. Solo necesitas tener Java instalado y guardar el archivo de la aplicación en una carpeta.

## Paso 1: instalar Java 21

Si ya tienes Java 21 o superior (lo puedes comprobar como se explica en [Requisitos del sistema](requisitos-del-sistema.md#como-saber-que-version-de-java-tienes)), salta al paso 2.

1. Entra en [adoptium.net](https://adoptium.net/temurin/releases/?version=21) (Eclipse Temurin, Java gratuito y oficial).
2. Elige **Windows**, **x64**, **JRE** y la versión **21 (LTS)**, y descarga el archivo **.msi**.
3. Abre el `.msi` y sigue el asistente. En la pantalla de componentes, marca estas dos opciones:
   * **Add to PATH**
   * **Set JAVA_HOME variable**
4. Termina la instalación. No hace falta reiniciar el ordenador.

{% hint style="info" %}
Las opciones **Add to PATH** y **Set JAVA_HOME** son las que usa AutoRenta para encontrar Java. Si no las marcas, la aplicación puede decir que no encuentra Java aunque esté instalado.
{% endhint %}

## Paso 2: descargar AutoRenta

AutoRenta se distribuye de dos formas. Las dos hacen exactamente lo mismo:

{% tabs %}
{% tab title="AutoRentaFX.exe (recomendado)" %}
Es el ejecutable de Windows. Lleva el icono de la aplicación y se abre con doble clic, sin ventanas de consola.

1. Descarga `AutoRentaFX.exe`.
2. Crea una carpeta para la aplicación, por ejemplo `C:\Programas\AutoRenta`, y guarda el archivo ahí.
3. Si quieres, haz clic derecho en el archivo → **Mostrar más opciones** → **Enviar a** → **Escritorio (crear acceso directo)**.
{% endtab %}

{% tab title="AutoRentaFX.jar" %}
Es el archivo Java original. Sirve si Windows bloquea el `.exe` (ver [más abajo](#windows-bloquea-la-aplicacion)).

1. Descarga `AutoRentaFX.jar` y guárdalo en una carpeta.
2. Ábrelo con doble clic, o desde el Símbolo del sistema:

```bash
cd C:\Programas\AutoRenta
java -jar AutoRentaFX.jar
```
{% endtab %}
{% endtabs %}

## Paso 3: primer arranque

Haz doble clic en `AutoRentaFX.exe`. En unos segundos se abre la ventana de AutoRenta:

<figure><img src=".gitbook/assets/01-pantalla-principal.png" alt="AutoRenta recién abierta" width="320"><figcaption><p>AutoRenta al abrirse por primera vez</p></figcaption></figure>

La aplicación ya viene con unos datos de ejemplo para que veas cómo funciona:

* Recogida dentro de 4 días a las 10:00.
* Devolución dentro de 7 días a las 10:00 (3 días de alquiler).
* La ciudad de recogida está vacía: es lo primero que tienes que rellenar.

A partir de aquí sigue el tutorial [Tu primera búsqueda paso a paso](tutoriales/primera-busqueda.md).

## Avisos de Windows en el primer arranque

### Windows protegió su PC (SmartScreen)

Como AutoRenta es una aplicación nueva y no está firmada por una empresa reconocida, la primera vez Windows puede mostrar una ventana azul que dice **«Windows protegió su PC»**.

1. Pulsa **Más información**.
2. Comprueba que el nombre de la aplicación es `AutoRentaFX.exe`.
3. Pulsa **Ejecutar de todas formas**.

Solo pasa la primera vez.

{% hint style="warning" %}
Haz esto solo si has descargado AutoRenta del enlace oficial de este manual. Nunca ejecutes de todas formas un programa que no sepas de dónde viene.
{% endhint %}

### Windows bloquea la aplicación

Si tienes activado **Control inteligente de aplicaciones** (Smart App Control, Windows 11), Windows bloquea directamente los `.exe` que no tienen firma digital, sin dar la opción de ejecutarlos de todas formas. En ese caso:

* Usa el archivo **`AutoRentaFX.jar`**. Se abre con Java, que sí está firmado, y funciona igual.
* No desactives el Control inteligente de aplicaciones solo para esto: es una protección del sistema y en muchas versiones de Windows no se puede volver a activar sin reinstalar.

### El antivirus avisa del archivo

Algunos antivirus desconfían de los `.exe` creados con Launch4j porque llevan un archivo `.jar` dentro. Es un falso positivo. Puedes añadir una excepción para la carpeta de AutoRenta o usar el `.jar`.

## Desinstalar AutoRenta

AutoRenta no escribe nada en el registro de Windows ni crea archivos fuera de su carpeta. Para desinstalarla:

1. Cierra la aplicación.
2. Borra `AutoRentaFX.exe` (o `AutoRentaFX.jar`) y su acceso directo si lo creaste.

Java no se desinstala con AutoRenta. Si ya no lo necesitas, quítalo desde **Configuración → Aplicaciones → Aplicaciones instaladas → Eclipse Temurin JRE**.

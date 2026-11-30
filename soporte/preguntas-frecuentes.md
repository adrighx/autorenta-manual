---
description: Solución a los problemas más habituales al abrir o usar AutoRenta.
---

# Preguntas frecuentes y problemas

## Problemas al abrir la aplicación

### Sale «AutoRenta necesita Java 21 o superior y no se ha encontrado en este equipo»

No tienes Java instalado, o Windows no sabe dónde está.

1. Pulsa **Aceptar**: se abre la página de descarga de Java.
2. Instala **Java 21 (JRE)** marcando **Add to PATH** y **Set JAVA_HOME variable**. Ver [Paso 1: instalar Java 21](../instalacion-y-primer-arranque.md#paso-1-instalar-java-21).
3. Vuelve a abrir AutoRenta.

### Sale «AutoRenta necesita Java 21 o superior. Actualiza Java…»

Tienes Java instalado, pero es una versión antigua (17, 11, 8…). Instala Java 21 o superior. Puedes tener varias versiones a la vez; AutoRenta usará una válida si está en el `PATH` o en `JAVA_HOME`.

### El .jar no se abre con doble clic, o se abre con WinRAR / 7-Zip

Windows tiene asociados los `.jar` a otro programa. Ábrelo desde el Símbolo del sistema:

```bash
cd carpeta\donde\esta\AutoRenta
java -jar AutoRentaFX.jar
```

O haz clic derecho → **Abrir con** → **Java(TM) Platform SE binary** y marca **Usar siempre esta aplicación**.

### Error «JavaFX runtime components are missing»

Solo pasa si alguien genera el `.jar` con `HelloApplication` como clase principal. La clase principal correcta es `Launcher`. Ver [Configuración y administración](../referencia/configuracion-y-administracion.md#generar-el-jar-ejecutable).

### Windows dice «Windows protegió su PC»

Es SmartScreen, porque el ejecutable no tiene firma digital. Pulsa **Más información → Ejecutar de todas formas**. Ver [Avisos de Windows](../instalacion-y-primer-arranque.md#avisos-de-windows-en-el-primer-arranque).

### Windows bloquea el .exe y no deja ejecutarlo

Tienes activado el **Control inteligente de aplicaciones**. Usa `AutoRentaFX.jar` en su lugar: funciona igual.

### Hago doble clic y no se abre otra ventana

La aplicación solo se puede abrir una vez: si ya está abierta, el `.exe` trae al frente la ventana que ya tienes (o avisa de que AutoRenta ya está abierto). Busca su ventana en la barra de tareas. Si no la ves, abre el **Administrador de tareas**, finaliza el proceso **AutoRentaFX** y vuelve a abrirla.

## Problemas de pantalla

### La ventana no cabe en la pantalla o se corta por abajo

La ventana mide 390 × 844 píxeles y no se puede redimensionar. Con la escala de Windows al 125 % o 150 % en pantallas de 1080 píxeles de alto (o en portátiles de 768) no cabe entera.

1. **Configuración → Sistema → Pantalla → Escala**: prueba con **100 %**.
2. Si usas el `.jar`, puedes ignorar la escala solo para AutoRenta:

```bash
java -Dglass.win.uiScale=1.0 -jar AutoRentaFX.jar
```

3. Oculta automáticamente la barra de tareas para ganar espacio (**Configuración → Personalización → Barra de tareas → Comportamientos**).

### Se ve borroso

Windows está escalando la ventana. Haz clic derecho en `AutoRentaFX.exe` → **Propiedades → Compatibilidad → Cambiar configuración de PPP alta** → marca **Invalidar el comportamiento de escalado de PPP alto** → **Aplicación**.

## Problemas al usar la aplicación

### No aparecen sugerencias al escribir la ciudad

* Comprueba que has escrito al menos una letra y que el cursor está en el campo.
* Si aparece «No hay oficinas en «…»», esa ciudad no tiene oficina. Mira la [lista de oficinas](../referencia/guia-de-referencia.md#oficinas-disponibles).
* Las sugerencias se cierran al pulsar `Esc` o al cambiar de campo. Escribe otra letra para que vuelvan a aparecer.

### No puedo elegir un día en el calendario

Los días en gris no son válidos: en la recogida, los anteriores a hoy; en la devolución, los anteriores al día siguiente a la recogida. Si quieres una devolución anterior, cambia primero la fecha de recogida.

### He escrito «Madrid» y me da error

Hay que elegir una **oficina** concreta de la lista (por ejemplo «Madrid · Aeropuerto T4»), no solo la ciudad.

### Marco «Devolver en otra ciudad» y no veo el botón de buscar

El botón está siempre abajo, fijo encima del menú. Lo que no cabe es el formulario: baja con la rueda del ratón para ver la ciudad de devolución.

### Mis reservas y Perfil no hacen nada

Son secciones de la próxima versión. De momento muestran un aviso.

## ¿No encuentras tu problema?

Pulsa **F1** dentro de la aplicación sobre el campo que te da problemas para ver su ayuda, o revisa el [Manual de uso](../manual-de-uso/pantalla-principal.md).

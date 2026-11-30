---
description: Qué datos maneja AutoRenta, cómo están organizados y qué se guarda.
---

# Datos que usa la aplicación

## ¿Se guarda algo en el ordenador?

**No.** La versión 1.0 de AutoRenta no guarda datos en disco: no crea archivos, no usa base de datos y no escribe en el registro de Windows. Los datos de la búsqueda solo existen mientras la aplicación está abierta. Al cerrarla, la próxima vez se abre con los valores iniciales.

{% hint style="info" %}
Por eso no hay que hacer copias de seguridad, y desinstalar la aplicación es tan sencillo como borrar el archivo.
{% endhint %}

## Oficinas

La lista de oficinas está incluida en la propia aplicación (clase `PrincipalController`, constante `OFICINAS`). Cada oficina es un texto con este formato:

```
<Ciudad> · <Lugar>
```

| Parte | Ejemplo | Para qué se usa |
| --- | --- | --- |
| Ciudad | `Madrid` | Comparar si la recogida y la devolución están en ciudades distintas |
| Separador | ` · ` (espacio, punto medio, espacio) | Separar la ciudad del lugar |
| Lugar | `Aeropuerto T4` | Distinguir las oficinas de una misma ciudad |

## Datos de una búsqueda

Cuando pulsas «Buscar coches», la aplicación trabaja con estos datos:

| Dato | Tipo en Java | Control de la pantalla | Ejemplo |
| --- | --- | --- | --- |
| Oficina de recogida | `String` | `TextField` (`tfCiudadRecogida`) | `Madrid · Estación de Atocha` |
| Fecha de recogida | `LocalDate` | `DatePicker` (`dpRecogida`) | `2026-12-04` |
| Hora de recogida | `String` (`HH:00`) | `ComboBox` (`cbHoraRecogida`) | `10:00` |
| Fecha de devolución | `LocalDate` | `DatePicker` (`dpDevolucion`) | `2026-12-07` |
| Hora de devolución | `String` (`HH:00`) | `ComboBox` (`cbHoraDevolucion`) | `10:00` |
| Devolver en otra ciudad | `boolean` | `CheckBox` (`chkOtraCiudad`) | `true` |
| Oficina de devolución | `String` | `TextField` (`tfCiudadDevolucion`) | `Barcelona · Estación de Sants` |
| Duración | `int` (días, calculado) | `Label` (`lblDuracion`) | `3` |

La duración no la escribe el usuario: se calcula con `ChronoUnit.DAYS.between(recogida, devolución)` cada vez que cambia una fecha.

## Archivos de la aplicación

| Archivo | Contenido |
| --- | --- |
| `AutoRentaFX.exe` | Ejecutable de Windows creado con Launch4j. Lleva dentro el `.jar` |
| `AutoRentaFX.jar` | Aplicación completa: código, librerías de JavaFX, pantalla (`principal.fxml`), estilos (`estilos.css`) e icono |
| `autorenta-launch4j.xml` | Configuración de Launch4j para volver a generar el `.exe` (solo para quien lo compila) |

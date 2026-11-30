---
description: Qué necesita tu ordenador para poder usar AutoRenta.
---

# Requisitos del sistema

## Requisitos mínimos

| Elemento | Requisito |
| --- | --- |
| Sistema operativo | Windows 10 o Windows 11 de **64 bits** |
| Java | **Java 21 o superior** (basta con el JRE, no hace falta el JDK) |
| Memoria RAM | 4 GB (la aplicación usa como máximo 256 MB) |
| Espacio en disco | 20 MB para la aplicación + unos 200 MB para Java |
| Pantalla | Al menos **900 píxeles de alto** disponibles (ver nota sobre la escala) |
| Conexión a Internet | No es necesaria para usar la aplicación |

{% hint style="warning" %}
**Java es obligatorio.** AutoRenta está hecha con Java y JavaFX. El archivo `AutoRentaFX.exe` no lleva Java dentro: usa el que tengas instalado en el equipo. Si no tienes Java 21 o superior, la aplicación te avisará y te llevará a la página de descarga.
{% endhint %}

## Cómo saber qué versión de Java tienes

1. Pulsa la tecla **Windows**, escribe `cmd` y abre el **Símbolo del sistema**.
2. Escribe este comando y pulsa **Enter**:

```bash
java -version
```

3. Mira el número que aparece en la primera línea:

```
java version "21.0.12" 2026-10-21 LTS
```

| Resultado | Qué significa |
| --- | --- |
| Empieza por `21` o un número mayor (`22`, `25`, `26`…) | Todo correcto, puedes usar AutoRenta |
| Empieza por `17`, `11`, `1.8`… | Tu Java es antiguo, tienes que instalar Java 21 |
| `"java" no se reconoce como un comando…` | No tienes Java instalado (o no está en el PATH) |

Cómo instalarlo está explicado en [Instalación y primer arranque](instalacion-y-primer-arranque.md#paso-1-instalar-java-21).

## Pantalla y escala de Windows

La ventana de AutoRenta tiene el tamaño de la pantalla de un móvil: **390 × 844 píxeles**, y no se puede cambiar de tamaño. Windows agranda las ventanas según la **escala** que tengas configurada (Configuración → Sistema → Pantalla → Escala):

| Resolución | Escala 100 % | Escala 125 % | Escala 150 % |
| --- | --- | --- | --- |
| 1366 × 768 | ⚠️ Se corta por abajo | ⚠️ Se corta | ⚠️ Se corta |
| 1920 × 1080 | ✅ Cabe | ⚠️ Se corta por abajo | ⚠️ Se corta |
| 2560 × 1440 | ✅ Cabe | ✅ Cabe | ✅ Cabe |
| 3840 × 2160 (4K) | ✅ Cabe | ✅ Cabe | ✅ Cabe |

{% hint style="info" %}
Lo que cuenta es la altura **después** de aplicar la escala: por ejemplo, 1080 píxeles al 125 % equivalen a 864, y quitando la barra de tareas no caben los 844 de la ventana más la barra de título.
{% endhint %}

Si la ventana no se ve entera, mira [La ventana no cabe en la pantalla](soporte/preguntas-frecuentes.md#la-ventana-no-cabe-en-la-pantalla-o-se-corta-por-abajo).

## Sistemas no soportados

* **Windows de 32 bits:** Java 21 solo existe en 64 bits.
* **macOS y Linux:** el archivo `.exe` solo funciona en Windows, y el `.jar` incluye las librerías gráficas de Windows. Para otros sistemas habría que generar el `.jar` en ese sistema operativo.

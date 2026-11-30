---
description: Qué hay en la pantalla de AutoRenta y para qué sirve cada parte.
---

# La pantalla principal

AutoRenta tiene una sola pantalla, organizada de arriba abajo en el mismo orden en que se rellenan los datos.

<figure><img src="../.gitbook/assets/02-pantalla-anotada.png" alt="Pantalla principal con sus partes numeradas"><figcaption><p>Partes de la pantalla principal</p></figcaption></figure>

| Nº | Componente | Tipo de control | Para qué sirve |
| --- | --- | --- | --- |
| 1 | Cabecera con el logo | Etiqueta | Identifica la aplicación |
| 2 | Ciudad de recogida | Campo de texto con sugerencias | Oficina donde recoges el coche. Ver [Ciudad de recogida](ciudad-de-recogida.md) |
| 3 | Fecha de recogida | Selector de fecha (calendario) | Día en que recoges el coche |
| 4 | Hora de recogida | Lista desplegable | Hora de recogida, de 08:00 a 20:00 |
| 5 | Fecha y hora de devolución | Calendario y lista desplegable | Cuándo devuelves el coche. Ver [Fechas y horas](fechas-y-horas.md) |
| 6 | Duración del alquiler | Aviso informativo | Días de alquiler, se calcula solo |
| 7 | Devolver el coche en otra ciudad | Casilla de verificación | Muestra el campo de ciudad de devolución. Ver [Devolver en otra ciudad](devolver-en-otra-ciudad.md) |
| 8 | Buscar coches | Botón principal | Comprueba los datos y busca. Ver [Buscar coches y mensajes](buscar-coches.md) |
| 9 | Menú inferior | Barra de pestañas | Buscar, Mis reservas y Perfil. Ver [Menú inferior y ayuda](menu-y-ayuda.md) |

## Cómo está pensada

* **Una sola columna, de arriba abajo.** Rellenas los datos en el orden en que aparecen, como en una app de móvil.
* **El botón principal siempre a la vista.** «Buscar coches» está fijo encima del menú, aunque el formulario haga scroll al mostrar más campos.
* **Controles grandes.** Todos los campos y botones miden al menos 48 píxeles de alto para que sea fácil pulsarlos.
* **Colores con buen contraste.** Los textos cumplen el nivel AA de las pautas de accesibilidad WCAG 2.1, así que se leen bien.

### Colores de la interfaz

| Color | Dónde se usa | Significado |
| --- | --- | --- |
| Azul `#1D4ED8` | Botón principal, borde del campo activo, pestaña activa | Acción principal o elemento seleccionado |
| Azul claro `#DBEAFE` | Aviso de duración | Información |
| Rojo `#B91C1C` | Borde del campo y mensaje de error | Hay algo que corregir |
| Gris `#475569` | Etiquetas y textos de ayuda | Información secundaria |

## Moverse con el teclado

AutoRenta se puede usar entera sin ratón:

| Tecla | Acción |
| --- | --- |
| `Tab` / `Mayús + Tab` | Pasar al campo siguiente / anterior |
| `Enter` | Pulsar «Buscar coches» desde cualquier campo |
| `Espacio` | Marcar o desmarcar la casilla, abrir una lista |
| `F1` | Ver la ayuda del campo seleccionado |
| `Esc` | Cerrar la lista de sugerencias |

La lista completa está en la [Guía de referencia rápida](../referencia/guia-de-referencia.md).

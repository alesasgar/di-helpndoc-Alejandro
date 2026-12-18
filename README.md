# Manual de ayuda de GymFit Manager

**Alumno/a:** Alejandro Sastre García  
**Usuario de GitHub:** alesasgar  
**Módulo:** Desarrollo de Interfaces · 2.º DAM  

## Enlaces de la entrega

| Entregable | Enlace |
|---|---|
| Ayuda web (GitHub Pages) | https://alesasgar.github.io/di-helpndoc-Alejandro/ |
| Manual en PDF | [entrega/manual.pdf](entrega/manual.pdf) |
| Manual en Markdown | [markdown/](markdown/) |
| Proyecto HelpNDoc | [ayuda/Ayuda_alesasgar.hnd](ayuda/Ayuda_alesasgar.hnd) |

## Mi aplicación

GymFit Manager es una aplicación de escritorio en JavaFX para la recepción de los gimnasios GymFit. Sirve para dar de alta a socios nuevos (datos personales, cuota, clases e IBAN) y para buscar, editar y dar de baja a los socios registrados. Está pensada para recepcionistas sin conocimientos técnicos.

Código de la aplicación: https://github.com/alesasgar/GymFit-Manager

![Pantalla principal](capturas/principal.png)

## Estructura del manual

| Tema | Help ID |
|---|---|
| Introducción | Introduccion |
| Requisitos e instalación | Instalacion |
| Primeros pasos | PrimerosPasos |
| Uso de la aplicación | Uso |
| └ Dar de alta un socio | AltaSocio |
| └ Consultar y gestionar socios | TablaSocios |
| └ Mensajes de error y avisos | MensajesError |
| └ Menús y atajos de teclado | AtajosTeclado |
| Preguntas frecuentes | FAQ |
| Acerca de | AcercaDe |

## Elementos de la biblioteca

- **Imágenes:** `CapturaPrincipal` (capturas/principal.png), `CapturaFormulario` (capturas/formulario-relleno.png), `CapturaGuardado` (capturas/socio-guardado.png), `CapturaError` (capturas/error.png), `CapturaMenuContextual` (capturas/menu-contextual.png).
- **Variables:** `NombreApp` = GymFit Manager, `Version` = 3.0. Se usan en Introducción, Requisitos e instalación, Primeros pasos, Preguntas frecuentes y Acerca de.
- **Plantilla HTML:** `GymFit HTML Template` (en `ayuda/plantilla-html/gymfit`), hija de la plantilla por defecto de HelpNDoc con los colores de la aplicación.
- **Palabras clave del índice (15):** alta de socio, cuota, tarifas, fecha de nacimiento, IBAN, buscar socio, menú contextual, dar de baja, mensajes de error, confirmación, atajos de teclado, instalación, requisitos, Java, versión.

## Uso de IA

He usado IA (Claude, de Anthropic) para redactar un primer borrador de los temas y para preparar un script que crea el proyecto HelpNDoc y genera las salidas HTML, PDF y Markdown.

# Requisitos e instalación

## Requisitos 

Para usar GymFit Manager 3.0 necesitas: 

* Windows 10 u 11.
* Java JDK 21 o superior.
* Una pantalla de al menos 1280 × 800 píxeles (la ventana no se puede hacer más pequeña de 1100 × 700).
* Para instalar desde el código: IntelliJ IDEA (trae Maven incluido) o Maven 3.9. 

## Instalación paso a paso 

1. Instala Java JDK 21 si no lo tienes. Para comprobarlo, abre una terminal y escribe java -version: debe aparecer la versión 21 o superior.
1. Descarga el código de la aplicación: git clone https://github.com/alesasgar/GymFit-Manager.git
1. Abre IntelliJ IDEA, pulsa **File › Open** y elige la carpeta **GymFit-Manager**. IntelliJ la detecta como proyecto Maven y descarga lo necesario.
1. Abre la pestaña **Maven** de la derecha y haz doble clic en **Plugins › javafx › javafx:run**.
1. Espera unos segundos: se abrirá la ventana **GymFit Manager — Alta de socio**. 

> Si prefieres la terminal, desde la carpeta del proyecto escribe mvn javafx:run. 

## Comprobar que funciona 

La ventana debe mostrar el formulario «Nuevo socio» y una tabla con cuatro socios de ejemplo. Si es así, continúa con Primeros pasos. Si la ventana no se abre, revisa las Preguntas frecuentes.

***
_Creado con el Personal Edition de HelpNDoc: [Maximice la eficiencia de su documentación con una herramienta de creación de ayuda](<https://www.helpndoc.com/es/noticias-y-articulos/2022-09-27-por-qu%C3%A9-utilizar-una-herramienta-de-creaci%C3%B3n-de-documentaci%C3%B3n-de-ayuda-en-vvezz-de-microsoft-word-para-producir-documentaci%C3%B3n-de-alta-calidad/>)_

# KDR-BrailleApp Traductor

Proyecto de Calidad de Software - 2024A

## Traductor de Braille

Desarrollado por: KDR Consultech

## Tabla de contenidos

- [KDR-BrailleApp](#kdr-brailleapp)
  - [Traductor de Braille](#traductor-de-braille)
  - [Tabla de contenidos](#tabla-de-contenidos)
  - [Introducción](#introducción)
  - [Requisitos del Sistema](#requisitos-del-sistema)
  - [Instalación](#instalación)
  - [Instalar Aplicación de Escritorio](#instalar-aplicación-de-escritorio)
  - [Uso de la Aplicación](#uso-de-la-aplicación)
    - [Guardar Traducción como PDF](#guardar-traducción-como-pdf)
    - [Guardar Traducción como PNG](#guardar-traducción-como-png)
    - [Limpiar cuadro de texto](#limpiar-cuadro-de-texto)
    - [Acerca De](#acerca-de)
  - [Resolución de Problemas](#resolución-de-problemas)
  - [Agradecimientos](#agradecimientos)
  - [Equipo de trabajo](#equipo-de-trabajo)
  - [Contacto](#contacto)

## Introducción

KDR-BrailleApp Traductor es una aplicación de escritorio que permite convertir texto alfabético a braille y viceversa, así como generar archivos PDF y PNG con el texto traducido. Además, integra reconocimiento de voz para facilitar la accesibilidad y el uso por personas con discapacidad visual.

## Requisitos del Sistema

- Python 3.11 o superior
- Paquetes necesarios:
  - tkinter
  - customtkinter
  - reportlab
  - vosk

## Instalación

1. **Instalar Python**: Asegúrese de tener Python 3.11 o superior instalado en su sistema. Puede descargar Python desde [python.org](https://www.python.org/).

2. **Instalar Dependencias**: Ejecute el siguiente comando para instalar las dependencias necesarias:

   ```bash
   pip install tkinter customtkinter reportlab vosk
   ```

3. **Clonar repositorio de la Aplicación**: Descargue el código fuente de la aplicación desde el repositorio o desde el archivo ZIP proporcionado.

4. **Ubicar Archivos**: Asegúrese de que el archivo principal BrailleApp_KDR.py y los recursos necesarios estén en el mismo directorio.

5. **Iniciar la Aplicación**: Para iniciar la aplicación, abra una terminal, navegue al directorio donde se encuentra BrailleApp_KDR.py y ejecute:

```bash
python BrailleApp_KDR.py
```

## Instalar Aplicación de Escritorio

1. **Descargar el archivo de instalación**: El instalador se encuentra en nuestro repositorio de GitHub:
   [Enlace de descarga VERSION 1.0](https://github.com/DarioRodriguez47/KDR-BrailleApp-Traductor/raw/main/BrailleApp_WIN_1.0_setup.rar)
   [Enlace de descarga VERSION 2.0](https://github.com/DarioRodriguez47/KDR-BrailleApp-Traductor/raw/main/BrailleApp_WIN_2.0_setup.rar)
   La descarga iniciará automáticamente, recuerda que el nombre del archivo es BrailleApp_WIN_X.X_setup.rar

2. **Inicio de la Instalación**: Una vez completada la descarga, ubica el archivo .rar (generalmente en Descargas), extrae el contenido y localiza el archivo BrailleApp_WIN_X.X_setup.exe. Ejecútalo (recomendado como administrador).

3. **Asistente de Aplicación**: Sigue los pasos del asistente de instalación. Para más información revisa nuestro manual de instalación.

## Uso de la Aplicación

Traducción de Texto a Braille

1. **Ingresar Texto**: En la ventana principal, introduzca el texto que desea convertir en el campo "Texto a Convertir".
2. **Traducción Automática**: La traducción a braille se realizará automáticamente y aparecerá en el campo "Texto en Braille".

### Guardar Traducción como PDF

1. **Hacer Clic en el botón "PDF"**: En la ventana principal, haga clic en el botón para guardar la traducción.
2. **Seleccionar Ubicación**: Elija la ubicación donde desea guardar el archivo PDF.
3. **Confirmación**: Aparecerá un mensaje confirmando que el archivo PDF se ha creado correctamente.

### Guardar Traducción como PNG

1. **Hacer Clic en el botón "IMG"**: En la ventana principal, haga clic en el botón para guardar la traducción.
2. **Seleccionar Ubicación**: Elija la ubicación donde desea guardar el archivo PNG.
3. **Confirmación**: Aparecerá un mensaje confirmando que el archivo PDF se ha creado correctamente.

### Limpiar cuadro de texto

1. **Hacer Clic en el botón "Limpiar"**: En la ventana principal, haga clic en el botón para limpiar el cuadro de texto.

### Acerca De

1. **Hacer Clic en "About"**: En el menú de la izquierda, haga clic en el botón "About".
2. **Información**: Aparecerá una ventana emergente con información sobre la aplicación.

## Resolución de Problemas

1. **Problema**: Error al guardar el archivo PDF
   Solución: Asegúrese de que la ruta seleccionada sea válida y que tenga permisos para escribir en esa ubicación.
2. **Problema**: La traducción a braille no aparece
   Solución: Asegúrese de que el campo de texto de entrada no esté vacío y que el formato del texto sea correcto.
3. **Problema**: La aplicación no se abre
   Solución: Verifique que Python esté instalado correctamente y que todas las dependencias necesarias estén instaladas. Ejecute la aplicación desde la terminal para ver cualquier mensaje de error.

## Agradecimientos

Queremos agradecer a todos los desarrolladores y probadores que han contribuido a esta versión. Su dedicación y esfuerzo han sido cruciales para el desarrollo de esta aplicación.

## Equipo de trabajo

| [Kevin Asimbaya](https://github.com/KevinEpn) | [Pamela Cruz](https://github.com/Pamec7) | [Lenin Rodríguez](https://github.com/DarioRodriguez47) | [Cristian Trávez](https://github.com/CristianDTV) | [Ismael Toala](https://github.com/Ismaelt21) |
| :-------------------------------------------: | :--------------------------------------: | :----------------------------------------------------: | :-----------------------------------------------: | :------------------------------------------: |
|                  Programador                  |               Programadora               |                  Analista y Diseñador                  |                      Tester                       |                    Tester                    |

## Contacto

Para más información, por favor contacte a KDR Consultech.

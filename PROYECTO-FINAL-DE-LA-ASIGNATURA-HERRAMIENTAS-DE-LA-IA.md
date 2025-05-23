## 1. Introducción a la Problemática de Facturación en la "Ferretería XYZ"

En sectores minoristas, como Ferreterías, automatizar la emisión de facturas, y mantener una base de datos actualizada de los clientes, permite gestionar de manera eficiente la facturación, beneficiando a la rentabilidad, y crecimiento del negocio. 
Implementar un sistema de factura ayuda a optimizar los procesos internos, pero también ayuda a que el cliente tenga una mejor experiencia.

## 2. Marco teórico de las tecnologías/librerías usadas /

**Matplotlib** es una biblioteca de visualización de dato en Python, creada por John D. Hunter en 2003, su nombre viene de MATLAB plotting, permite generar   gráficos en dos dimensiones, histogramas, diagramas de barras, gráficos de dispersión, etc, similar a MATLAB, pero en entorno de código abierto, es decir, visualizaciones de alta calidad de datos, empelada en áreas como la ciencia de datos y el análisis de datos. La forma estándar de importar matplotib es con la abreviatura plt, sintaxis de pyplot. Actualmente, se usa en el campo de machine learning, física y finanzas.

**Bokeh** es una biblioteca de visualización interactiva para Python, permite crear gráficos modernos y dinámicos en navegadores web, proviene del término fotográfico japones boke, hace referencia a la capacidad de la librería para enfocar lo importante en visualizaciones, destacando por su flexibilidad y rendimiento con datos grandes, desarrollado en el 2012 por la empresa Continuum Analytics, actualmente Anaconda. ``

**PyWalker** es una herramienta de visualizaciones y exploración de datos intergradas en Python, su origen del nombre combina Python con Walker (explorador), hace mención a la función de caminar o navegar por los datos, es de código abierto, usa en el análisis rápido de datos, lanzada públicamente en el 2022 por Kanaries.````

## 3.  Descripción del dataset usado /

    Base datos: Ventas contiene los datos:Fecha, CodCliente, Factura, Total, Producto, Cantidad, Precio

    CVS: Clientes contiene los datos: CodCliente, Cliente, Dirección, Teléfono, Latitud, Longitud

## 4. Descripción de los pasos realizados en el proyecto /
        1. Instalación de Jupyter Lab !pip install Jupyter Lab
        2. Instalación de Librerías !pip install pygwalker matplotlib bokeh pandas numpy
        3. Subir el servicio de Jupyter Lab 
        4. Creamos el proyecto, en GitHub el repositorio TrabajoFinal de dominio público, cargamos nuestra base de datos y el csv.
        5. En Jupyter Lab clonamos nuestro repositorio de GitHub localmente
        6. En el archivo TrabajoAcademicoFinal.ipynb:
              * Importamos las librerías pandas, instalamos con pip install pandas sqlalchemy pyodbc, y el sistema de gestión de bases de datos relacional.
              * Descargar e instalar Microsoft ODBC Driver 17 for SQL Server (x64)desde el link:https://go.microsoft.com/fwlink/?linkid=2266337
              * Conectamos a la base de datos y cargamos la tabla al dataset dfVentas
              * Leemos el dataset Clientes.csv
              * Unimos el dataset Cliente.csv y la base de datos Ventas en un solo archivo, mediante la columna de referencia común, que es codCliente
              * Imprimimos en pantalla y guardamos el nuevo dataset dfCompleto
              * Leemos el dataset dfCompleto
              * Trabajamos con los datos en visualizaciones
                   a. Importamos las librerías matplotlib.pyplot as plt
                   b. Importamos las librerías import pygwalker as pyg
                   c. Importamos las librerías from bokeh.plotting import figure, show from bokeh.models import ColumnDataSource, 
                      from bokeh.io import output_notebook
              * En el cmd añadimos los cambios al repositorio de GitHub
                  a. git add .
                  b. git commit -m “cambios”
                  c. git push origin main

##  4.1. Incluir una breve descripción de las visualizaciones generadas /

      * Gráfica el Top 10 de los Clientes que mas han comprado con el total de compras: Agrupa los clientes para saber sus totales de compra,
        luego ordena de forma descendente y finalmente solo toma los Top.
![imagen](https://github.com/user-attachments/assets/49ce18ae-647e-4463-b688-e07191ada617)


      * Gráfica las Ventas por mes del año 2024 

![imagen](https://github.com/user-attachments/assets/cd067d8e-1a0f-48dd-8bb8-43fefc104895)

      * Gráfica el producto mas vendido en el 2024: Agrupa los productos para saber sus cantidades,luego ordena de forma descendente,
        y finalmente solo toma los Top, se define un DataFrame, para agregar los Top de Productos con sus registros.
![imagen](https://github.com/user-attachments/assets/6c145b2f-b147-4993-9b04-4fb7f356a89d)

## 5.  Conclusiones /

Jupyter Lab nos demostró su flexibilidad al integrar múltiples librerías, además de un entorno amigable, que nos permitió trabajar en este proyecto, programado en Python con librerías como Pandas para nuestros dataset, y Boken resulto una herramienta poderosa para visualizaciones interactivas, Matplotlib gracias a su integración con pandas, nos permitió hacer visualizaciones estadísticas, con muy pocas líneas de código, PygWalker fue útil para una exploración más rápida de la relación entre datos. `Además, fue una experiencia enriquecedora ya que trabajamos optimizando el proceso de análisis, desde la preparación de los datos hasta la generación de las visualizaciones.

## 6. Bibliografía.
Bokeh.(s.f.).https://docsbokehorg.translate.goog/en/latest/?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc

DataScientest. (s. f.).https://datascientest.com/es/todo-sobre-matplotlib-2

Jupyter. (s. f.).https://jupyter.org/

Kanaries. (s. f.). https://docs.kanaries.net/es/pygwalker/index


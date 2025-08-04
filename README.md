# 📊 Análisis de Datos en Power BI – Caso Appol (2025)

Este proyecto simula una empresa ficticia llamada **Appol**, donde se analizan ingresos y gastos por región y producto.  
Se construyó un **dashboard interactivo** con indicadores como utilidad y porcentaje de margen, utilizando Power BI Desktop.  
El desarrollo incluyó transformación de datos con Power Query, modelado de datos y creación de medidas DAX básicas.

---

## 🎯 Objetivos del Proyecto

- Importar datos desde Excel.
- Transformar y limpiar la información con Power Query.
- Modelar relaciones entre tablas (productos, regiones, datos).
- Crear visualizaciones profesionales para toma de decisiones.
- Calcular indicadores clave con DAX.
- Publicar el reporte en línea para visualización web.

---

## 🧮 Medidas DAX creadas

| Medida           | Fórmula DAX                             | Descripción                          |
|------------------|------------------------------------------|--------------------------------------|
| Total Ingresos   | `SUM(Datos[Ingresos])`                  | Suma total de ingresos por filtro    |
| Total Gastos     | `SUM(Datos[Gastos])`                    | Suma total de gastos por filtro      |
| Utilidad         | `[Total Ingresos] - [Total Gastos]`     | Beneficio neto                       |
| Margen %         | `DIVIDE([Utilidad], [Total Ingresos])`  | Porcentaje de margen sobre ingresos |

---

## 📌 Dashboard Final

![Dashboard Final](Dashboard.PNG)

Este dashboard permite analizar la utilidad total por región y por año, con segmentadores por continente y tipo de producto.  
Incluye leyenda por color, etiquetas interactivas y herramienta de exploración por filtros y tooltips.

---

## 🧠 Buenas Prácticas Aplicadas

- **Interfaz limpia y jerárquica**: Sección superior con KPIs y visuales distribuidas horizontalmente.
- **Lectura de izquierda a derecha**: Indicadores clave al inicio para facilitar la interpretación.
- **Uso de colores coherentes**: Alineados con la temática del proyecto.

---

## 📁 Archivos del Proyecto

- `Appol Datos.xlsx`: Base de datos original.
- `Informe Appol.pbix`: Archivo Power BI del reporte.
- `Dashboard.PNG`: Captura del dashboard final.
- `README.md`: Documento explicativo del caso.

---

### 🔗 Publicación

Este reporte puede publicarse en línea desde Power BI Desktop con la opción “Publicar en Web”.  
El enlace generado permite acceder desde cualquier navegador sin cuenta de Microsoft.  
Para compartir de forma privada, se requiere **Power BI Pro**.

---

> Proyecto desarrollado por **Héctor Alejandro** como parte de su portafolio profesional de Análisis de Datos (2025).

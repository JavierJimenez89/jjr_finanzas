# jjr_finanzas – Aplicación de Gestión Financiera

Aplicación de escritorio desarrollada en Python para la gestión de finanzas personales.  
Permite registrar ingresos y gastos, organizar movimientos por categorías y visualizar estadísticas mediante gráficos.

---

## Tecnologías utilizadas

- Python
- Tkinter (Interfaz gráfica)
- SQLite (Base de datos)
- Matplotlib (Visualización de datos)
- ReportLab (Exportación a PDF)
- JSON (Gestión de categorías)
- CSV (Exportación de datos)

---

## Funcionalidades

- Registro de ingresos y gastos
- Operaciones CRUD sobre base de datos SQLite
- Validación de datos de entrada
- Clasificación por categorías
- Categorías personalizadas almacenadas en JSON
- Exportación de movimientos a CSV
- Exportación de movimientos a PDF
- Visualización de estadísticas con Matplotlib
- Gráficos anuales y mensuales
- Gráficos 3D de análisis financiero

---

## Descripción del proyecto

La aplicación permite gestionar movimientos financieros mediante una interfaz de escritorio intuitiva.  
Los registros se almacenan localmente en SQLite, permitiendo consultas por mes y año.

Incluye herramientas de análisis visual mediante gráficos y opciones de exportación para facilitar el tratamiento de datos.

Proyecto desarrollado como proyecto académico de DAM (Desarrollo de Aplicaciones Multiplataforma).

---

## Ejecución del proyecto

1. Instalar Python 3.x

2. Instalar dependencias necesarias:

```bash
pip install matplotlib reportlab tkcalendar numpy pillow
```

3. Ejecutar la aplicación:

```bash
python JJR_finanzas.py
```

---

## Estructura del proyecto

```
jjr_finanzas/
 ├── JJR_finanzas.py
 ├── categorias.json
 ├── finanzas.db
 └── documentacion/
      ├── Memoria_TFG.pdf
      └── Presentacion_TFG.pptx
```

---

## Autor

Proyecto desarrollado por JJR

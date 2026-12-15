# Proyecto7Sprint7
# Vehicle Analytics Dashboard
## Descripción del proyecto
Vehicle Analytics Dashboard es una aplicación web interactiva desarrollada con Python y Streamlit que permite explorar y visualizar información de anuncios de venta de vehículos usados en Estados Unidos.

La aplicación utiliza el conjunto de datos `vehicles_us.csv` y proporciona herramientas de visualización que facilitan la comprensión de características de los vehículos, como su kilometraje y distribución dentro del conjunto de datos.

El objetivo del proyecto es facilitar el análisis de información mediante gráficos interactivos que permitan identificar patrones y explorar los datos de manera sencilla.

## Aplicación desplegada
**URL de Render: https://proyecto7sprint7.onrender.com

## Tecnologías utilizadas
- Python
- Pandas
- Streamlit
- Plotly
- Jupyter Notebook

## Estructura del repositorio
El repositorio contiene los siguientes archivos:
- `app.py`: contiene el código principal de la aplicación web desarrollada con Streamlit.
- `EDA.ipynb`: notebook destinado al Análisis Exploratorio de Datos (EDA), donde se examina la estructura, calidad, distribución y características del conjunto de datos.
- `vehicles_us.csv`: archivo con los datos de anuncios de vehículos usados.
- `requirements.txt`: lista las bibliotecas de Python necesarias para ejecutar el proyecto.
- `.gitignore`: especifica los archivos y carpetas que Git debe ignorar.
- `README.md`: documentación general del proyecto e instrucciones de ejecución.

## Instalación y ejecución local
### 1. Clonar el repositorio
git clone https://github.com/ElianPacheco14/Proyecto7Sprint7.git

### 2. Entrar a la carpeta del proyecto
cd Proyecto7Sprint7

### 3. Crear un entorno virtual
python3 -m venv venv

### 4. Activar el entorno virtual
En macOS o Linux:
source venv/bin/activate

### 5. Instalar las dependencias
pip install -r requirements.txt

### 6. Ejecutar la aplicación
streamlit run app.py

La aplicación se abrirá en el navegador, normalmente en:
http://localhost:8501

## Análisis Exploratorio de Datos
El análisis exploratorio se desarrolla en el notebook `EDA.ipynb`. En él se examinan las dimensiones del conjunto de datos, tipos de variables, valores faltantes, registros duplicados, estadísticas descriptivas y distribuciones de las variables mediante visualizaciones.

## Autor
Elian Leonardo Pacheco Correa
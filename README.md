Con todo el contexto que hemos trabajado sobre tu código (el servidor FastAPI, el algoritmo de fotopletismografía PPG con la cámara, el análisis de datos de estrés/salud y la comparación con Pandas), te he preparado un `README.md` súper profesional y estructurado a la medida exacta de tu proyecto.

Solo tienes que copiar el siguiente texto y pegarlo en tu archivo `README.md`:

```markdown
# 🩺 Diagnóstico Asistido Por Inteligencia Artificial

Un sistema integral que combina procesamiento de señales fisiológicas e inteligencia artificial para asistir en la evaluación de la salud física y emocional de los pacientes. 

Este proyecto se enfoca en la recolección de métricas de salud utilizando **fotopletismografía (PPG)** a través de la cámara de un teléfono celular para calcular el ritmo cardíaco (BPM), cruzando estos datos con encuestas psicológicas y hábitos de vida para un diagnóstico más completo.

## ✨ Características Principales

* **Medición de Ritmo Cardíaco (PPG):** Extracción del pulso cardíaco analizando las variaciones de intensidad lumínica (valores rojos) capturadas por la cámara del dispositivo.
* **Procesamiento de Señales Avanzado:** Uso de filtros Butterworth y algoritmos de detección de picos (`scipy.signal`) para limpiar y estabilizar la señal de ruido generado por el movimiento.
* **Análisis de Espectro (SNR):** Cálculo de la relación señal-ruido mediante la Transformada Rápida de Fourier (FFT) para evaluar la calidad de cada ventana de medición.
* **Registro Integral del Paciente:** Recolección de variables físicas, académicas y psicológicas (calidad de sueño, niveles de estrés, actividad física, etc.).
* **API REST de Alto Rendimiento:** Backend desarrollado con **FastAPI** para una comunicación fluida, validación de datos en tiempo real y guardado seguro en base de datos.
* **Análisis y Visualización:** Scripts automatizados para comparar la efectividad y el error medio (MAE) de la cámara frente a las mediciones manuales usando Pandas y Matplotlib.

## 🛠️ Tecnologías Utilizadas

* **Framework Web:** Python 3, FastAPI, Uvicorn
* **Base de Datos y ORM:** SQLAlchemy, Pydantic
* **Procesamiento Científico:** NumPy, SciPy (Signal processing)
* **Análisis de Datos:** Pandas, Matplotlib

## 🚀 Instalación y Uso Local

Sigue estos pasos para levantar el servidor de desarrollo en tu computadora:

### 1. Clonar el repositorio
```bash
git clone [https://github.com/Alberto299/Diagnostico_Asistido_Por_Inteligencia_Artificial.git](https://github.com/Alberto299/Diagnostico_Asistido_Por_Inteligencia_Artificial.git)
cd Diagnostico_Asistido_Por_Inteligencia_Artificial

```

### 2. Crear y activar un entorno virtual

```bash
python -m venv .venv

# En Windows:
.venv\Scripts\activate
# En Mac/Linux:
source .venv/bin/activate

```

### 3. Instalar dependencias

```bash
pip install fastapi uvicorn sqlalchemy scipy numpy pandas matplotlib pydantic

```

### 4. Ejecutar el servidor

Arranca la aplicación utilizando Uvicorn:

```bash
uvicorn main:app --reload

```

El servidor estará corriendo en `http://127.0.0.1:8000`.

> 💡 **Tip:** Puedes probar la API visualmente accediendo a la documentación de Swagger UI en `http://127.0.0.1:8000/docs`.

## 📡 Endpoints Principales

* `POST /api/medir`: Guarda los datos demográficos y biométricos del usuario. Si la aplicación no envía el BPM pre-calculado, este endpoint lo extrae analizando el arreglo de valores rojos enviados en la carga útil.
* `GET /api/mediciones`: Recupera todo el historial de estudios almacenados.
* `POST /api/debug-senal`: Herramienta de desarrollo que desglosa una señal en bruto, aplica filtros y devuelve la amplitud, el SNR y estimaciones de BPM por ventanas de 10 segundos.

## 📊 Módulo de Análisis

El proyecto incluye soporte para el procesamiento del archivo CSV extraído de la base de datos (`respuestas_estudio_etiquetas.csv`), el cual limpia los datos corruptos o vacíos y genera gráficas de contraste entre el `bpm_camara` y el `bpm_manual`.

---

*Desarrollado por [Alberto299](https://www.google.com/search?q=https://github.com/Alberto299).*

```

```

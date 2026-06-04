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

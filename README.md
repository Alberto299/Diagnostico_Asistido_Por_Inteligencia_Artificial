


# 🩺 Diagnóstico Asistido Por Inteligencia Artificial (PCG)

Un sistema integral Full-Stack diseñado para asistir a profesionales de la salud en la detección temprana de anomalías cardíacas. Este proyecto procesa archivos de audio de **fonocardiogramas (PCG)** y utiliza modelos de Machine Learning para clasificar los latidos en tres categorías: **Sano**, **Click** o **Soplo**.

El sistema cuenta con un backend robusto en **Node.js/Express** para la gestión de usuarios, almacenamiento seguro en base de datos **MySQL**, y una pasarela de comunicación con módulos matemáticos en **Python** para la extracción de características acústicas.

---

## ✨ Características Principales

* **Clasificación Inteligente:** Utiliza modelos predictivos (`RandomForest`, `DecisionTree` mediante Scikit-Learn y PyCaret) para evaluar el estado cardíaco del paciente con un alto grado de confianza.
* **Procesamiento de Señales (DSP):** Limpieza de audio, filtros Butterworth, obtención de envolvente de Shannon y extracción de coeficientes **MFCC** y RMS.
* **Segmentación Automática:** Identificación algorítmica de los ciclos cardíacos (S1 y S2) ignorando el ruido de fondo.
* **Gestión de Pacientes e Historial:** Interfaz médica protegida con autenticación segura (`bcrypt` y sesiones) para subir archivos y registrar diagnósticos.
* **Módulo de Reentrenamiento Automático:** Un panel de administración (`retrain_eval.py` y `server.js`) que permite entrenar nuevos modelos candidatos usando *Cross-Validation*, evaluar sus métricas (Accuracy, F1-Score) y promoverlos a producción sin apagar el servidor.

---

## 🛠️ Stack Tecnológico

**Backend & Web:**
* Node.js & Express.js
* Autenticación: `express-session`, `bcrypt`
* Base de Datos: MySQL (`mysql2`)
* Frontend: HTML5, CSS3 (Interfaces responsive: Login y Dashboard)

**Inteligencia Artificial & DSP (Python):**
* `librosa` & `scipy`: Procesamiento de audio y filtros.
* `scikit-learn` & `pycaret`: Modelado de Machine Learning.
* `python_speech_features`: Extracción de MFCCs.
* `pandas` & `numpy`: Manipulación de datos.
* `joblib`: Serialización de modelos (`.pkl`).

---

## 📂 Arquitectura del Proyecto

| Archivo | Descripción |
| :--- | :--- |
| `server.js` | Servidor principal (Node.js). Maneja rutas, subida de audios (`multer`), base de datos y ejecuta los scripts de Python. |
| `classify.py` / `arboldeprediccion.py` | Scripts de inferencia. Reciben un audio, extraen características y devuelven el diagnóstico en JSON. |
| `train.py` | Script para entrenar el modelo base iterando sobre una carpeta local de audios médicos. |
| `retrain_eval.py` | Evalúa datasets nuevos, entrena un modelo candidato y devuelve métricas detalladas al administrador. |
| `AUX_segmentation_method.py` | Lógica matemática pesada para encontrar los picos (Heartbeats) y separar el sonido en ciclos. |
| `index.html` / `login.html` | Vistas principales para el acceso médico y la herramienta de subida/análisis. |

---

## 🚀 Instalación y Uso Local

### 1. Requisitos Previos
* Instalar **Node.js** (v14 o superior)
* Instalar **Python 3.8+**
* Un servidor de **MySQL** (XAMPP, WampServer, o MySQL nativo).

### 2. Clonar el repositorio
```bash
git clone [https://github.com/Alberto299/Diagnostico_Asistido_Por_Inteligencia_Artificial.git](https://github.com/Alberto299/Diagnostico_Asistido_Por_Inteligencia_Artificial.git)
cd Diagnostico_Asistido_Por_Inteligencia_Artificial

```

### 3. Configurar el entorno de IA (Python)

Crea un entorno virtual e instala las dependencias científicas:

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Instalar librerías
pip install -r requirements.txt

```

### 4. Configurar el Backend (Node.js & Base de Datos)

Inicializa el proyecto de Node e instala sus dependencias:

```bash
npm install express multer mysql2 express-session bcrypt body-parser xlsx

```

Asegúrate de tener una base de datos MySQL llamada `hospital_db` y modifica las credenciales (usuario/contraseña) en la línea 30 del archivo `server.js`.

### 5. Ejecutar el Sistema

Abre tu terminal en la raíz del proyecto y levanta el servidor:

```bash
node server.js

```

Accede desde tu navegador a `http://localhost:5001`. El sistema te pedirá iniciar sesión antes de permitirte subir audios de fonocardiogramas.

---
### 6. resultados
<img width="1047" height="515" alt="image" src="https://github.com/user-attachments/assets/d0ea814a-d4ff-4534-a6cb-c6b575910e7f" />
<img width="952" height="730" alt="image" src="https://github.com/user-attachments/assets/2f0a4c3a-e79a-48ee-a47f-1c5dde5605e6" />
<img width="936" height="1077" alt="image" src="https://github.com/user-attachments/assets/ac6ca6b1-ce3f-4c26-91c9-5b3653660805" />
<img width="909" height="870" alt="image" src="https://github.com/user-attachments/assets/ea10ffd3-9601-4595-a956-f49ffbaf9a2b" />





```


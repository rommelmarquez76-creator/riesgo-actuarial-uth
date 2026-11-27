1. # 🎯 Predicción de Riesgo Actuarial

**Estudiante:** Rommel Donald Barahona Márquez  
**Correo:** rommelmarquez76@gmail.com  
**Universidad:** UTH (Universidad Tecnológica Centroamericana)  
**Materia:** Computación en la Nube  
**Año:** 2026

---

## Descripción

Aplicación web construida con **Streamlit** que predice el nivel de 
riesgo actuarial de asegurados utilizando Machine Learning:

- 🧠 **K-means** → Clustering de perfiles de riesgo (Bajo, Medio, Alto)
- 🎯 **SVM** → Clasificación supervisada
- 🤖 **Groq AI** → Generación de recomendaciones personalizadas

---

## Estructura del proyecto
models/
├── app.py # Aplicación principal Streamlit
├── insurance.csv # Dataset de seguros médicos
├── kmeans_riesgo_actuarial.pkl # Modelo K-means entrenado
├── svm_riesgo_actuarial.pkl # Modelo SVM entrenado
├── model_metadata.json # Metadatos y mapa de riesgo
├── requirements.txt # Dependencias de Python
└── .gitignore # Archivos excluidos de Git

2. Instalar dependencias
pip install -r requirements.txt

3. Configurar la API Key de Groq
   GROQ_API_KEY = "Mi CLAVE DE API"

4. Ejecutar la aplicación
   streamlit run app.py

5. Uso de la aplicación
Ingresa los datos del asegurado (edad, sexo, IMC, hijos, fumador, región, cargos).
Presiona "Evaluar".
El sistema te devuelve:
Nivel de riesgo (Bajo / Medio / Alto)
luster asignado por K-means
3 recomendaciones personalizadas generadas por IA

6. Muestra los resultados del modelo

7. Tecnologías utilizadas
Python 3.11
Streamlit (frontend web)
Pandas / NumPy (manipulación de datos)
Scikit-learn 1.5.1 (ML)
Joblib (serialización de modelos)
Groq AI (LLM para recomendaciones)
GitHub (control de versiones)

8. Las capturas
9. © 2026 - Rommel Márquez | UTH - Computación en la Nube

3. Abajo haz clic en **"Commit new file"**.

---

## 🚀 BONUS: Despliegue en Streamlit Cloud (link público)

Si quieres que tu profesor abra tu app desde cualquier computadora sin instalar nada:

1. Ve a **https://share.streamlit.io**
2. Inicia sesión con GitHub.
3. **"New app"** → selecciona tu repo `riesgo-actuarial-uth`.
4. Main file: `app.py` → **Deploy**.
5. En **Settings → Secrets** agrega `GROQ_API_KEY`.

En 2 minutos tendrás algo como:
https://riesgo-actuarial-uth-cv3vuknntt5iwfhslwsr3t.streamlit.app/




## Etapa 2 — Aumentación, Reentrenamiento y Aplicación Web

En esta etapa se extendió el proyecto mediante técnicas de **aumentación de datos**, **reentrenamiento activo del modelo** y el desarrollo de una **aplicación web interactiva** para predicción y actualización del modelo.

---

## Informe final

El informe completo de la Etapa 2 se encuentra en:

```
Informe/Informe_Etapa2.pdf
```

### Video en YouTube con resultados

[![Proyecto1-Etapa2-Grupo16](https://img.youtube.com/vi/ULybEREooFY/0.jpg)](https://www.youtube.com/watch?v=ULybEREooFY)

Incluye:

- Comparación entre el modelo base y el modelo reentrenado con aumentación.  
- Documentación del backend, frontend y pipeline de reentrenamiento.  
- Roles, horas, reuniones, retos y puntos a mejorar.  

---

## Aumentación de datos

**Notebook:** `notebooks/augmentation_etapa2.ipynb`

Ejecutar en Jupyter o VS Code para generar ejemplos sintéticos de la clase ODS 1 mediante prompting con OpenAI:


El dataset aumentado se guarda como:

```
data/Datos_proyecto_aumentado.xlsx
```

---

## Backend — API de Clasificación (FastAPI + Docker)

**Ruta principal:** `app/backend/app/main.py`

### Construcción y ejecución del contenedor

```bash
# Construir imagen Docker
docker build -t ods-classifier-api .

# Eliminar contenedor previo (si existe)
docker rm -f ods-api-container

# Ejecutar el contenedor
docker run -d -p 8000:8000 --name ods-api-container   -v "$(pwd)/data:/app/data"   -v "$(pwd)/models:/app/models"   ods-classifier-api
```

### Endpoints disponibles

- `POST /predict` — Clasifica un texto ciudadano según su ODS.  
- `POST /retrain` — Reentrena el modelo con nuevos datos etiquetados.  
- `GET /retrain/status/{task_id}` — Consulta el estado del reentrenamiento.  

Acceso a la documentación interactiva:  
👉 [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Reinicio del backend (borrar datos y modelo)

Si deseas reiniciar el backend y eliminar los datos añadidos por los usuarios:

```bash
rm -f ./data/retraining_data.csv
rm -f ./models/ods_classifier.pkl
```

Luego reconstruye y ejecuta nuevamente el contenedor:

```bash
docker build -t ods-classifier-api .
docker rm -f ods-api-container
docker run -d -p 8000:8000 --name ods-api-container   -v "$(pwd)/data:/app/data"   -v "$(pwd)/models:/app/models"   ods-classifier-api
```

---

## 💻 Frontend — Aplicación Web (React + Vite + TailwindCSS)

**Ruta:** `app/frontend/`

### Instalación y ejecución

```bash
cd app/frontend
yarn install
yarn dev
```

La aplicación se ejecuta en:  
👉 [http://localhost:5173](http://localhost:5173)

### Funcionalidades

- Predicción del ODS asociado a un texto ingresado.  
- Reentrenamiento del modelo con nuevos ejemplos etiquetados.  
- Monitoreo del progreso del reentrenamiento (polling del endpoint `/retrain/status`).  
- Interfaz moderna y responsiva en modo oscuro.  


## Requerimientos técnicos

- **Python ≥ 3.9**  
- **Docker ≥ 24.0**  
- **Node.js ≥ 18.0**  
- **Yarn ≥ 1.22 o 4.x**  
- Librerías principales:  
  `fastapi`, `scikit-learn`, `imblearn`, `pandas`, `spacy`, `nltk`

---

## Uso de IA
- Usamos IA para la generación de datos aumentados parea el ODS1
- Usamos IA para redacción en español
- usamos IA para debuggear algunas metodos en el backend que no funcionaban
- Usamos IA para solucionar problemas con la conexión del frontend al backend

## Créditos

- **Carlos Díaz** — Líder del proyecto, backend y despliegue.  
- **Esteban Quiroga** — Ingeniería de datos y reentrenamiento.  
- **Andy Ortiz** — Frontend y aumentación de datos.  

---

# Mes 1: Fundamentos de Python y Conceptos Básicos de IA (Versión Extensa y Detallada)

En este mes sentamos las bases de Python y una introducción a Machine Learning clásico. Consta de 4 semanas (1 a 4).

---

## Semana 1 (10–12 hrs)

### Objetivo
Instalar y configurar tu entorno de Python; adquirir la base de la sintaxis de Python.

### Contenido Detallado

1. **Instalación y Configuración**  
   - Instala Python 3.x desde [python.org](https://www.python.org/downloads/).  
   - Aprende a crear y activar entornos virtuales con `venv` o `conda` para manejar dependencias.  
   - Familiarízate con un IDE o editor de código: Visual Studio Code, PyCharm o Jupyter Notebooks.

2. **Sintaxis Básica de Python**  
   - Tipos de datos primitivos: `int`, `float`, `str`, `bool`.  
   - Estructuras de control: `if-elif-else`, bucles `for` y `while`.  
   - Introducción a colecciones: `list`, `dict`, `tuple`.

3. **Pequeños Ejercicios**  
   - Crear un “Hola Mundo” y un script que pida al usuario su nombre y lo salude.  
   - Practicar operaciones aritméticas y condicionales.

#### ¿Por qué es importante?
- Python es la **base** para casi todo en IA (scripts, manejo de datos, APIs).
- Un entorno virtual bien configurado evita conflictos de librerías y hace tus proyectos más organizados.

#### Ejemplo de Aplicación
- Con un **script** que pida un texto al usuario, podrías en el futuro “conectarlo” a un LLM (lo verás en Mes 2).  
- Si planeas hacer automatizaciones para tu pipeline de música o video (Mes 5), este conocimiento es crucial.

### Recursos Recomendados (Semana 1)
- **freeCodeCamp (Python)** – gratis, con tutoriales largos (subtítulos en español).  
- **Codecademy: “Learn Python”** – plataforma interactiva (en inglés, a veces con subtítulos).  
- **Kaggle Micro-Courses (Intro a Python)** – ejercicios prácticos online.

---

## Semana 2 (10–12 hrs)

### Objetivo
Profundizar en funciones, módulos y manejo de datos con `pandas`.

### Contenido Detallado

1. **Funciones y Módulos**  
   - Definir funciones con `def`, parámetros, valores de retorno.  
   - Uso de módulos y librerías estándar (`math`, `random`, etc.).  
   - Manejo de errores con `try-except`.

2. **Introducción a `pandas`**  
   - Lectura de archivos CSV (`pd.read_csv()`), exploración con `df.head()`, `df.describe()`.  
   - Seleccionar y filtrar datos, agregaciones simples (mean, count).

3. **Proyecto Pequeño**  
   - Leer un archivo CSV real (por ejemplo, un dataset de Kaggle), mostrar estadísticas de recuento, promedio, máximo, mínimo.  
   - Practicar limpieza de datos (eliminar valores nulos, formatear columnas).

#### ¿Por qué es importante?
- Manejo de datos es esencial para entrenar IA, filtrar datasets o preprocesar información.  
- Te servirá en Mes 2 y en Mes 5 si necesitas manipular grandes volúmenes de texto, metadatos de audio/video, o cualquier dataset.

#### Ejemplo de Aplicación
- Podrías convertir un CSV de **metadatos de tus canciones** (autor, fecha, género) en un dataframe `pandas` y más tarde aplicar IA para clasificarlas o generar recomendaciones.

### Recursos Recomendados (Semana 2)
- **Udemy: “Complete Python Bootcamp” (Jose Portilla)** – curso pagado, muy popular.  
- **Kaggle Micro-Courses: Intro a pandas** – ejercicios prácticos concisos.  
- **Documentación oficial de Python** para profundizar en funciones y módulos.

---

## Semana 3 (10–12 hrs)

### Objetivo
Familiarizarse con los conceptos esenciales de ML y ver un ejemplo práctico con `scikit-learn`.

### Contenido Detallado

1. **Conceptos de ML**  
   - Aprendizaje supervisado vs. no supervisado, set de entrenamiento y test, sobreajuste (overfitting).  
   - Métricas: precisión (accuracy), recall, F1-score.

2. **Práctica con `scikit-learn`**  
   - Instalar `scikit-learn` (`pip install scikit-learn`).  
   - Usar el dataset de Iris para entrenar un modelo (por ejemplo, `RandomForestClassifier`).  
   - Separar datos en train/test, entrenar, predecir, medir exactitud.

3. **Mini-ejemplo**  
   - Mostrar un confusion matrix si es posible, o al menos la precisión.

#### ¿Por qué es importante?
- Aunque gran parte del plan se orienta a LLMs, entender la base del ML tradicional te enseña cómo evaluar y medir rendimiento.  
- En Mes 5 podrías querer clasificar tus clips de audio/video según ciertos criterios.

#### Ejemplo de Aplicación
- Podrías clasificar “clips de audio aptos o no aptos” si tuvieras un dataset etiquetado. Con scikit-learn, sabrías medir la precisión del clasificador.

### Recursos Recomendados (Semana 3)
- **Andrew Ng’s “Machine Learning”** en Coursera (con subtítulos en español).  
- **fast.ai - “Practical Deep Learning for Coders”** – más enfocado en deep learning, en inglés.  
- **Documentación de scikit-learn** ([scikit-learn.org](https://scikit-learn.org/)).

---

## Semana 4 (10–12 hrs)

### Objetivo
Introducción a la **Ingeniería de Prompts** (Prompt Engineering) con ChatGPT / GPT-4.

### Contenido Detallado

1. **Uso Básico de ChatGPT / GPT-4**  
   - Crear prompts simples y observar resultados.  
   - Experimentar con estilos de pregunta (instrucciones detalladas vs. breves, roles).

2. **Prompt Engineering Inicial**  
   - Conceptos: zero-shot, few-shot, chain-of-thought.  
   - Ejemplos: “Explica un tema complejo a un niño de 5 años”, “Genera un resumen de este texto…”, “Dame 5 ideas para un video”.

3. **Documentar Resultados**  
   - Crea tu propio “Prompt Cookbook”: anota prompts efectivos y salidas logradas.

#### ¿Por qué es importante?
- En Mes 2 profundizarás en LLMs y verás cómo estructurar prompts para obtener calidad.  
- La ingeniería de prompts es la **base** de la automatización con ChatGPT y otras IA generativas, incluyendo la aplicación a contenido musical o guiones de video.

#### Ejemplo de Aplicación
- Puedes pedirle a ChatGPT que escriba la **letra de una canción** o un **guion de video**. Si no sabes “ingeniería de prompts”, la salida será pobre.

### Recursos Recomendados (Semana 4)
- **OpenAI Documentation (Prompt Examples)**  
- **Learn Prompting** ([learnprompting.org](https://learnprompting.org))  
- Blogs de la comunidad (Medium, dev.to) sobre ejemplos de prompts.

---

**Siguiente**: [Mes 2: LLMs y Prompt Engineering](Mes-2-LLMs)
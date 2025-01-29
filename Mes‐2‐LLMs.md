# Mes 2: LLMs, Prompt Engineering Avanzado y Agentes (Versión Extensa)

En este mes conectarás Python con la API de OpenAI, usarás frameworks (LangChain, etc.) y crearás agentes que automaticen pasos.

---

## Semana 5 (10–12 hrs)

### Objetivo
Conectar Python con la API de OpenAI y entender parámetros (temperature, max_tokens, top_p, etc.).

### Contenido Detallado

1. **OpenAI Python Library**  
   - `pip install openai`, configuración de keys en [OpenAI](https://platform.openai.com/account/api-keys).  
   - Parámetros: `temperature`, `max_tokens`, `top_p` (cómo afectan la creatividad de la respuesta).

2. **Prompts Dinámicos**  
   - Uso de cadenas de formato (`f-strings`) para inyectar variables en el prompt.  
   - Parsear la respuesta (JSON, texto plano, etc.).

3. **Script de Consola**  
   - Pregunta al usuario algo, manda la consulta a GPT, imprime la respuesta.  
   - Control básico de errores (si la API falla).

#### ¿Por qué es importante?
- Es la base para “hablar” con los modelos desde Python, esencial para automatizaciones o apps web.  
- En Mes 5 puedes usar esta misma lógica para generar guiones de video, letras de canciones, etc., de forma programática.

#### Ejemplo de Aplicación
- Generar un borrador de un post de redes sociales. Pides al usuario un tema, y GPT te entrega un texto final.

### Recursos (Semana 5)
- **OpenAI Docs**, **openai-cookbook (GitHub)**

---

## Semana 6 (10–12 hrs)

### Objetivo
Explorar frameworks como LangChain y crear cadenas de prompts.

### Contenido Detallado

1. **LangChain Basics**  
   - Cadenas (chains), memory, prompt templates.  
   - Secuencias típicas: “resumir texto → generar preguntas → formatear resultado”.

2. **Mini Proyecto**  
   - Crear un chain que reciba un texto y realice 2-3 pasos (resumen, Q&A, etc.).  
   - Ajustar parámetros (temperature, top_p).

3. **Automatización**  
   - Integrar con Python scripts para un pipeline. Podrías leer un archivo, pasarle su contenido a la chain, y guardar la salida en disco.

#### ¿Por qué es importante?
- LangChain (u otros frameworks) te permiten orquestar varios pasos en la generación de contenido.
- En Mes 5, podrías usar “chains” para:  
  1) Generar la letra de una canción,  
  2) Pasarla a otra tool que cree base musical,  
  3) Integrar voice cloning.

#### Ejemplo de Aplicación
- Un pipeline que lea artículos y genere un “resumen + 5 preguntas” para subir a una plataforma educativa.

### Recursos (Semana 6)
- **LangChain Docs** ([python.langchain.com](https://python.langchain.com/en/latest/))  
- **YouTube**: “LangChain tutorial” con subtítulos  
- Blogs de la comunidad.

---

## Semana 7 (10–12 hrs)

### Objetivo
Crear AI Agents que automaticen varias tareas (Auto-GPT, BabyAGI).

### Contenido Detallado

1. **Agentes en LangChain**  
   - Uso de “herramientas” (búsquedas web, calculadoras, etc.).  
   - Razonamiento multi-paso, planeación automatizada.

2. **Auto-GPT / BabyAGI (opcional)**  
   - Exploración de repos en GitHub.  
   - Comprender “auto-loop” (el agente se asigna subtareas hasta cumplir un objetivo).

3. **Proyecto**  
   - Un agente que reciba una meta (p.ej., “Encuentra las últimas noticias de IA”), busque datos, y genere un informe final.

#### ¿Por qué es importante?
- La automatización es clave para grandes flujos de trabajo, especialmente en Mes 5 cuando quieras generar contenido en masa (videos, redes, etc.).  
- Te muestra cómo la IA puede autogestionarse pasos.

#### Ejemplo de Aplicación
- Programar un agente que, cada día, lea tendencias de Twitter, resuma la info y cree un post listo para publicar.

### Recursos (Semana 7)
- **Auto-GPT (GitHub)**, **BabyAGI (GitHub)**  
- Sección “Agents” en la documentación de LangChain.

---

## Semana 8 (10–12 hrs)

### Objetivo
Refinar Prompt Engineering y explorar embeddings/fine-tuning.

### Contenido Detallado

1. **Prompt Engineering Avanzado**  
   - Roles (system, user, assistant).  
   - “Chain-of-thought” oculto o visible.  
   - Control de la longitud y estilo de la respuesta.

2. **Embeddings / Fine-Tuning**  
   - Búsqueda semántica (Pinecone, Weaviate) para RAG.  
   - Fine-tuning GPT-3 con datos propios (costos, limitaciones).

3. **Caso Práctico**  
   - Almacenar tus descripciones de videos o letras de canciones en una base vectorial y consultarlas con semántica.

#### ¿Por qué es importante?
- Para Mes 5, si manejas una **gran librería** de contenido (música, videos, guiones), embeddings te permiten buscar y reutilizar partes específicas.
- Fine-tuning te ayuda a que el modelo hable con tu estilo o tu “voz de marca”.

#### Ejemplo de Aplicación
- Un chatbot que “recuerda” toda tu discografía y te sugiere nuevas ideas de colaboración o fusiones de estilo.

### Recursos (Semana 8)
- **OpenAI Cookbook** para embeddings y fine-tuning  
- **Pinecone**, **Weaviate** docs

---

**Siguiente**: [Mes 3: Integración Web y Despliegue](Mes-3-Web)